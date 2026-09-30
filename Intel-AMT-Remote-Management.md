# Intel AMT Remote Management

Operational runbook for out-of-band management of the `m920q` (Intel AMT),
including resurrection and power control from outside the home LAN and while
the host is powered off (S5).

## Topology

| Component | Address | Notes |
|---|---|---|
| Fritz!Box edge (WAN v4) | `116.204.198.109` | Static IPv4 on Fonira (AS51184, `116.204.196.0/22`) |
| Fritz!Box LAN | `192.168.178.1` | Home gateway, does the DNAT |
| m920q host OS | `192.168.178.2` | Shares MAC with the ME |
| Intel ME (AMT) | `192.168.178.10` | Independent of host power state |
| Shared MAC | `E8:6A:64:9F:A0:50` | Host NIC and ME are one NIC |

External ports (Fritz port-share record `landevice3256`, name `m920q-amt`):

| External | Internal | Purpose |
|---|---|---|
| `116.204.198.109:41973/tcp` | `192.168.178.10:16992` | WS-Man over HTTP (non-TLS) |
| `116.204.198.109:16993/tcp` | `192.168.178.10:16993` | WS-Man over TLS (primary path) |
| `192.168.178.10:16993/tcp` (v6) | `2a02:1748:dd4d:9990::10` | Same, IPv6 |

The share targets are derived from the record's `interfaceId ::0:0:0:10`, not
from `localIpv4` (which is `.2`): a hairpin capture shows DNAT landing on
`116.204.198.109:63848 -> 192.168.178.10:16992`. On the host, the NIC's ME
filter delivers `dst-.10` frames to the ME before host RX, so tcpdump and
`amt_guard` never see them. Local and tailnet access to AMT (`16992`) is
handled by `lms.service` plus `amt-relay.service` (socat `.2:26992` ->
`127.0.0.1:16992`) and the `amtfix` nftables table; see the inline comments in
`hosts/m920q/default.nix` for the design.

## Talking to the ME over TLS

The ME only negotiates TLS 1.2 with legacy renegotiation and presents a
certificate from the local AMT CA (reissued 2026-09-28, pinned in
`secrets/secrets.yaml`, see PR #346). A working invocation:

```bash
# legacy-renego.cnf:
#   openssl_conf = openssl_init
#   [openssl_init]
#   ssl_conf = ssl_sect
#   [ssl_sect]
#   system_default = system_default_sect
#   [system_default_sect]
#   Options = UnsafeLegacyRenegotiation

OPENSSL_CONF=legacy-renego.cnf curl \
  --cacert ca.crt --tls-max 1.2 --ciphers 'DEFAULT@SECLEVEL=1' \
  --digest -u "admin:$AMT_PASSWORD" --max-time 12 \
  'https://116.204.198.109:16993/wsman' -X POST \
  -H 'Content-Type: application/soap+xml;charset=UTF-8' \
  --data-binary @get.xml -w 'HTTP=%{http_code}\n'
```

Without `OPENSSL_CONF` the handshake fails on renegotiation; without
`--ciphers DEFAULT@SECLEVEL=1` modern OpenSSL refuses the ME's cipher suite;
without `--cacert` the CA must be trusted on the client (see below).

Reading `https://116.204.198.109:16993/` (root path) answers `303`, which is a
cheap liveness probe that needs no credentials. After bursts of rapid
connections the ME can transiently drop a request (`HTTP=000`); retrying after
a quiet second returns `200`.

## Power control

Power state changes use the `CIM_PowerManagementService` class with
`RequestPowerStateChange`. The method is only accepted from remote WS-Man
clients, not from the local host. Supported `PowerState` values (Intel AMT SDK
reference): `2` Power Up, `5` Power Cycle, `8` Power Down, `10` Reset.
`ManagedElement` is a reference to `CIM_ComputerSystem` with selectors
`CreationClassName=CIM_ComputerSystem` and `Name=ManagedSystem`.

```xml
<Envelope xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xmlns:xsd="http://www.w3.org/2001/XMLSchema"
  xmlns:a="http://schemas.xmlsoap.org/ws/2004/08/addressing"
  xmlns:w="http://schemas.dmtf.org/wbem/wsman/1/wsman.xsd"
  xmlns:p="http://schemas.dmtf.org/wbem/wscim/1/cim-schema/2/CIM_PowerManagementService"
  xmlns="http://www.w3.org/2003/05/soap-envelope">
  <Header>
    <a:Action>http://schemas.dmtf.org/wbem/wscim/1/cim-schema/2/CIM_PowerManagementService/RequestPowerStateChange</a:Action>
    <a:To>/wsman</a:To>
    <w:ResourceURI>http://schemas.dmtf.org/wbem/wscim/1/cim-schema/2/CIM_PowerManagementService</w:ResourceURI>
    <a:MessageID>506</a:MessageID>
    <a:ReplyTo><a:Address>http://schemas.xmlsoap.org/ws/2004/08/addressing/role/anonymous</a:Address></a:ReplyTo>
    <w:OperationTimeout>PT60S</w:OperationTimeout>
  </Header>
  <Body>
    <p:RequestPowerStateChange_INPUT>
      <p:PowerState>8</p:PowerState>
      <p:ManagedElement>
        <a:Address>http://schemas.xmlsoap.org/ws/2004/08/addressing/role/anonymous</a:Address>
        <a:ReferenceParameters>
          <w:ResourceURI>http://schemas.dmtf.org/wbem/wscim/1/cim-schema/2/CIM_ComputerSystem</w:ResourceURI>
          <w:SelectorSet>
            <w:Selector Name="CreationClassName">CIM_ComputerSystem</w:Selector>
            <w:Selector Name="Name">ManagedSystem</w:Selector>
          </w:SelectorSet>
        </a:ReferenceParameters>
      </p:ManagedElement>
    </p:RequestPowerStateChange_INPUT>
  </Body>
</Envelope>
```

A successful invoke returns HTTP 200 with `<ReturnValue>0</ReturnValue>`.

### Measured timings (S5 power test, 2026-09-30)

| Event | Result |
|---|---|
| Power Down (`8`) issued | host `192.168.178.2` stops answering in **2-3 s** |
| Power Up (`2`) issued | ping `.2` back at **t+41 s**, ssh ready at **t+41 s** (BIOS/GRUB dominates; kernel to sshd is a few seconds) |
| Power button fallback | not needed in either direction |

Run `sync` on the host before a Power Down. The cut is non-graceful (S5);
NixOS with ZFS survived it cleanly: `zpool status -x` reports all pools
healthy, no replay or corruption errors, and only the standing Lenovo ACPI
`AE_ALREADY_EXISTS` XHC boot noise.

## Behavior in S5 (host off)

Verified on 2026-09-30:

- The ME stays fully reachable on the external path while the host is off.
  An authenticated WS-Man `Get` over `116.204.198.109:16993` returned
  HTTP 200 during S5, and a phone on cellular data (no Wi-Fi, no CA
  installed) received the certificate warning at the same URL during S5,
  proving reachability from a real carrier vantage.
- The Fritz!Box wake-on-demand feature wakes the host when a *port share of
  the record* is used. Sleep detection takes roughly two minutes: share
  probes issued right after power-down were ignored, while a WS-Man attempt
  just after that window triggered a wake (boot roughly 28 s later).
- A quiet window with no share traffic does not self-boot: the second S5
  window lasted 5 m 45 s with zero probes and the host stayed off until
  `PowerState=2` was issued.

Operational consequence: do not probe port 16993/41973 if you want the host
to stay asleep, and expect share probes to wake it after about two minutes.

## Fritz!Box port-share constraints

The single record `landevice3256` carries both identities (host lease `.2`,
ME `interfaceId ::10`), and the FRITZ!Box model leaves no room for a second
record:

- Creating an additional manual record with the shared MAC fails with
  `Die MAC-Adresse wird bereits benutzt.` Omitting the MAC fails with
  `Die IP-Adresse wird bereits von einem anderen Gerät verwendet!`. Both
  failures are atomic `saveerror` responses; no partial state is written.
- The record's `localIpv4` (`.2`) is lease-bound and not writable through
  `port_edit`: a post that changes it returns `edify state=ok` but re-reading
  shows the old value. `interfaceId`, by contrast, is writable (write3 used
  it to pin `::0:0:0:10`).
- The record carries exactly three rules (AMT 41973, AMT-TLS 16993,
  AMT-TLS 16993 v6), `allow_pcp_and_upnp=false`, `upnp_count=0`, and the
  Fritz-global PCP setting is disabled. Nothing has resurrected in over 20
  minutes of observation across reboots and power cycles.

Tailscale does not need a Fritz!Box share at all: with zero rules and zero
mappings, `tailscale ping m920q` answers `direct 116.204.198.109:41641` in
about 1 ms. Outbound connections from the host leave a NAT pinhole at the
Fritz!Box that inbound traffic reuses, and LAN peers connect directly. A
manual Tailscale freigabe is therefore unnecessary and was deliberately not
re-added after write4 removed it.

## External reachability: hairpin vs WAN

- Connections originating on the home LAN to `116.204.198.109` are hairpin:
  the Fritz!Box SNATs them onto `eno1` (visible in captures as
  `116.204.198.109:<port> -> 192.168.178.x`). A hairpin PASS says nothing
  about the WAN path; only a true WAN source (carrier phone, external
  datacenter) counts.
- Phone on cellular: PASS twice (host up, and host in S5), no client CA
  required to observe the certificate warning.
- Datacenter sources (check-host nodes) stopped passing on 2026-09-29
  13:12:10, after a 6/6 PASS at 12:05:26. The Fritz!Box is byte-identical to
  the working era (shares, filters, blacklist, pages, log all clean), and
  host+ME share one MAC, so the working hypothesis is an ISP/Fonira-side
  inbound filter on hosting-ASNs sources. Linux maps ICMP code 13 (admin
  prohibited) to `EHOSTUNREACH`, and the ICMP source itself is not observable
  from here, which is an accepted limitation of the attribution.

Check-host quirks: the `node=` parameter is ignored and requests run against
the full 59-node pool (each run is a burst of connections against the
Fritz!Box), and report pages display UTC.

## Post-power-test health checklist

```bash
ssh m920q 'systemctl is-system-running; zpool status -x'
ssh m920q 'systemctl is-active lms amt-relay tailscaled comin'
# AMT TLS still answers after the host reboot (ME is independent):
curl ... https://116.204.198.109:16993/   # expect 303/200
```

Expected: `running`, `all pools are healthy`, all four units `active`.

## Trusting the AMT certificate on a client (optional)

Reachability tests and WS-Man scripting work with `--cacert ca.crt` and do
not require a trusted client store. Installing the AMT Local CA only removes
the browser certificate warning:

- Android: Settings -> Security -> Encryption & credentials -> Install a
  certificate -> CA certificate, then select the `ca.crt` exported from the
  AMT TLS material (serial `D7AE5AF2010ED25BA1ED735C3B31C53194457A69`).
- Browsers that ignore the system CA store (Firefox) need the CA imported
  into their own certificate store.

## Disclosed incidents

- One failed Fritz!Box login on 2026-09-29 (a stray newline in front of the
  base64 credential) and one suspected empty-password attempt on 2026-09-30
  when a sops extraction failed; both were single-shot, never repeated.
- One unintended check-host full-pool burst on 2026-09-30 around 13:30 when
  the `node=` filter was found to be ignored.

## See also

- [Emergency Recovery](Emergency-Recovery) for general recovery workflows
- [Secret Management](Secret-Management) for reading `amt.password` and the
  TLS material from sops
- `hosts/m920q/default.nix` for the local AMT path (LMS, amt-relay, amtfix)
- PRs [#340](https://github.com/FelixSchausberger/nixos/pull/340) and
  [#356](https://github.com/FelixSchausberger/nixos/pull/356) for the native
  AMT refactor this runbook exercises

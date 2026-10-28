# Intel AMT Remote Management

Operational runbook for out-of-band management of the `m920q` (Intel AMT),
including resurrection and power control from outside the home LAN and while
the host is powered off (S5).

## Emergency access (short path)

When the m920q is unreachable — host down, wedged, or sitting in an emergency
shell — work top to bottom. The management engine runs on its own power and
network, so it answers while the host is off.

1. **Router, from any network.** MyFRITZ! (`https://myfritz.net/`) reaches the
   FRITZ!Box off-LAN; `http://192.168.178.1` works on the home network. The
   router can also wake the host (Heimnetz → the m920q → "Computer starten").
2. **AMT management UI.** `https://<WAN IPv4>:16993` from anywhere, or
   `https://192.168.178.10:16993` on the LAN (accept the certificate warning).
   This UI is status and network configuration only — it has no console.
3. **Serial console (SOL).** `amtterm-m920q` on a LAN host reads the password
   and CA from sops and lands on the host's `ttyS0` login and the BIOS/ME
   screens. Over the WAN, `amtterm -C ca.crt -u admin <WAN IPv4> 16995` — the
   redirection listener is served through the FRITZ!Box DNAT.
4. **KVM.** The ME's KVM is enabled; drive it with a redirection client
   (MeshCommander) over the same redirection ports.
5. **Power.** The AMT power methods below start, stop or cycle the host out of
   band, independent of the OS.

The dashboard's Access tab carries the same links, but the dashboard runs on
the m920q, so it is gone exactly when it is needed. The private break-glass note
is the authoritative copy of the addresses and the AMT password.

## Topology

| Component | Address | Notes |
|---|---|---|
| Fritz!Box edge (WAN v4) | `<WAN IPv4>` | Static IPv4 on the ISP (Fonira, AS51184) |
| Fritz!Box LAN | `192.168.178.1` | Home gateway, does the DNAT |
| m920q host OS | `192.168.178.2` | Shares MAC with the ME |
| Intel ME (AMT) | `192.168.178.10` | Independent of host power state |
| Shared MAC | `<ME MAC>` | Host NIC and ME are one NIC |

External ports (Fritz port-share record `landevice3256`, name `m920q-amt`):

| External | Internal | Purpose |
|---|---|---|
| `<WAN IPv4>:16993/tcp` | `192.168.178.10:16993` | Management UI over TLS (works from the WAN) |
| `<WAN IPv4>:16995/tcp` | `192.168.178.10:16995` | SOL/KVM over TLS (works from the WAN) |
| `<WAN IPv4>:41973/tcp` | `192.168.178.10:16992` | Dead: AMT 12 dropped the unsecure `16992` |

The share targets are derived from the record's `interfaceId ::0:0:0:10`, not
from `localIpv4` (which is `.2`): a hairpin capture shows DNAT landing on
`<WAN IPv4>:63848 -> 192.168.178.10:16992`. On the host, the NIC's ME
filter delivers `dst-.10` frames to the ME before host RX, so tcpdump and
`amt_guard` never see them. Local and tailnet access to AMT (`16992`) is
handled by `lms.service` plus `amt-relay.service` (socat `.2:26992` ->
`127.0.0.1:16992`) and the `amtfix` nftables table; see the inline comments in
`hosts/m920q/default.nix` for the design. The record carries only IPv4 rules:
the ISP-delegated IPv6 /64 rotates, which moves the ME's address and stales the
certificate's IPv6 SAN, so the IPv6 path is deliberately unmaintained.

The ME answers only the TLS ports to network clients: AMT 12 dropped the
unsecure `16992`/`16994`, so the dead `41973` rule was removed (2026-10-27).
Both remaining rules (`16993`, `16995`) resolve through the record and reach
the ME from the WAN.

### Router record binding invariant (the 2026-10-27 incident)

The FRITZ!Box port-share resolves the DNAT to the `m920q-amt` device record's
current IP. When the ME became ARP-silent at a MEBx exit (2026-10-27), the
router rebound the record's permanent IPv4 to `192.168.178.2`, and every AMT
DNAT delivered to the host — which listens on none of the AMT ports — so WAN
and hairpin went dark while WS-Man over the LMS relay kept answering, with no
alert. Re-assigning the record's permanent IPv4 to `192.168.178.10`
(Heimnetz → Netzwerk → `m920q-amt` → IPv4-Einstellungen) restored both WAN
ports instantly, confirmed with a full SOL session over the WAN IP.

Invariants and recovery, monitored by the `AmtWanDown` alert (the prober runs
on the m920q; its hairpin follows the same DNAT rule resolution the WAN path
takes):

- The record's permanent IPv4 stays `192.168.178.10`. Never assign it back
  to `192.168.178.2`: the rules resolve to the record and would point at the
  host.
- Both ports failing at once means the ME's network engine went silent (it
  can do so after MEBx sessions). Recovery: unplug the power cord for 60 s
  and boot; afterwards re-check the FRITZ!Box record and re-apply the `.10`
  assignment if it drifted.
- `16993` open while `16995` fails means the record binding drifted.
  Recovery: FRITZ!Box UI, re-assign the permanent IPv4 to
  `192.168.178.10`.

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
  'https://<WAN IPv4>:16993/wsman' -X POST \
  -H 'Content-Type: application/soap+xml;charset=UTF-8' \
  --data-binary @get.xml -w 'HTTP=%{http_code}\n'
```

Without `OPENSSL_CONF` the handshake fails on renegotiation; without
`--ciphers DEFAULT@SECLEVEL=1` modern OpenSSL refuses the ME's cipher suite;
without `--cacert` the CA must be trusted on the client (see below).

Reading `https://<WAN IPv4>:16993/` (root path) answers `303`, which is a
cheap liveness probe that needs no credentials. After bursts of rapid
connections the ME can transiently drop a request (`HTTP=000`); retrying after
a quiet second returns `200`.

## Serial console (SOL) and KVM

The ME serves its console and KVM on the redirection ports; the unencrypted
`16994` is closed, so both use TLS on `16995`. The redirection listener is
enabled (`AMT_RedirectionService.ListenerEnabled = true`) and KVM is enabled
(`CIM_KVMRedirectionSAP.EnabledState` = Enabled but Offline) — both ME-side
settings, not host state, and they survive host reboots.

Serial console, from a fleet host (reads the password and CA from sops):

```bash
amtterm-m920q        # -> m920q login: on the host's ttyS0
```

Off-LAN, same handshake against the WAN IP from any host that holds the AMT
CA and password (the phone stays browser-only — Termux carries no `amtterm`):

```bash
AMT_PASSWORD=... amtterm -C /tmp/amt_ca.crt -u admin "<WAN IPv4>" 16995
# or from a tailnet client to the ME's LAN address directly:
AMT_PASSWORD=... amtterm -C /tmp/amt_ca.crt -u admin 192.168.178.10 16995
```

`amtterm` picks the TLS port once `-C <CA>` is given. SOL also carries the BIOS
and ME screens, which is the only way to reach the BIOS remotely.

KVM rides the same redirection ports and needs a client that speaks the AMT KVM
protocol; [MeshCommander](https://www.meshcommander.com/) is the practical one.
Plain RFB/VNC on port `5900` is not an option: it is unsupported on AMT 12.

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
  An authenticated WS-Man `Get` over `<WAN IPv4>:16993` returned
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
- The record carries two IPv4 rules (AMT-TLS 16993, AMT-SOL/KVM 16995); both
  reach the ME from the WAN and from hairpin. The dead `41973 -> 16992` rule
  was removed on 2026-10-27 (AMT 12 dropped the unsecure `16992`). The
  record's permanent IPv4 must stay `192.168.178.10` (see the record binding
  invariant above).
  `allow_pcp_and_upnp=false`, `upnp_count=0`, and the Fritz-global PCP setting
  is disabled. Nothing has resurrected in over 20 minutes of observation across
  reboots and power cycles.

Tailscale does not need a Fritz!Box share at all: with zero rules and zero
mappings, `tailscale ping m920q` answers `direct <WAN IPv4>:41641` in
about 1 ms. Outbound connections from the host leave a NAT pinhole at the
Fritz!Box that inbound traffic reuses, and LAN peers connect directly. A
manual Tailscale freigabe is therefore unnecessary and was deliberately not
re-added after write4 removed it.

## External reachability: hairpin vs WAN

- Connections originating on the home LAN to `<WAN IPv4>` are hairpin:
  the Fritz!Box SNATs them onto `eno1` (visible in captures as
  `<WAN IPv4>:<port> -> 192.168.178.x`). A hairpin PASS does not prove a
  carrier/WAN vantage, but since the port-share resolves to the device
  record (not a fixed IP), the hairpin exercises the same DNAT rule
  resolution an off-LAN client takes — the `amt_tcp` blackbox probe (on the
  m920q, job `blackbox-amt` in `monitoring.nix`) exploits exactly that to
  alert `AmtWanDown` when the record binding drifts or the ME goes silent.
  Byte-level WAN-side filters (e.g. the hosting-ASN drops below) remain
  outside its view; only a true WAN source counts for that class.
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
curl ... https://<WAN IPv4>:16993/   # expect 303/200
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

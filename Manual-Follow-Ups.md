# Manual Follow-Ups

Settings and one-off repairs that live outside the flake: device configuration
the repository cannot manage declaratively, plus problems that are expected to
recur. Each entry gives the symptom, why it matters, and the steps.

## Phone (pixel-9a) tailnet reliability

**Symptoms.** Two distinct failures, both now understood:

1. **Enabling Tailscale kills the phone's internet.** Every Android app loses
   DNS while the tunnel is up; raw IP connectivity still works, so it looks
   like "no internet".
2. **The phone drops off the tailnet** for minutes to hours (63 s to 9318 s
   observed 2026-10-12/13) and returns only when the Tailscale app is opened.

**Root cause 1 (upstream, the same defect as 2): the app's resolver dies with
the app, and Android keeps sending every app query to it.** While the app is
healthy, MagicDNS at `100.100.100.100` answers and everything resolves. When
the app freezes (root cause 2) that resolver stops answering, but Android still
routes all app DNS to it, so *all* lookups fail and the phone looks like it has
no internet while raw IP connectivity and the tunnel socket still work (`ping
example.com` -> unknown host after ~36 s; `ping 8.8.8.8` and the tailnet still
answer). The tailnet originally carried no global nameservers, so even a healthy
app returned:

```
gojni: dns: resolver: forward: no upstream resolvers set, returning SERVFAIL
```

for every non-tailnet name; adding global nameservers fixes that half but cannot
survive the freeze.

**Fix: do not route the phone's DNS through Tailscale.** Turn **"Use Tailscale
DNS" off** in the app. Android then uses the underlying network's resolver on
every network, so a freeze can no longer take the internet down. MagicDNS names
stop resolving and come from the phone's repo-managed `/etc/hosts` instead
(`droid/default.nix`, fed by the `tailnetIp` field in `lib/hosts.nix`), and ad
blocking moves to **Android's Private DNS** (see the steps). The tailnet keeps
**Override local DNS off** so the servers continue to use AdGuard; the public
global nameservers added while diagnosing are unused once Override is off and
can be removed.

**Root cause 2 (upstream): Android freezes the app and the VpnService stops
answering.** The phone is already battery-unrestricted (`com.tailscale.ipn` is
in the deviceidle whitelist) and always-on VPN is set, so Doze is not the
cause. Recovery coincides with the app being un-frozen and its foreground
service restarted (`am_unfreeze: com.tailscale.ipn` ->
`am_foreground_service_start: com.tailscale.ipn/.IPNService`), and the control
plane keeps reporting the peer **Online** while pings go unanswered for hours.
Two open upstream defects match: tailscale/tailscale#15736 and Google
issuetracker 421945090. The flake cannot fix this; recovery needs the app to be
opened (or unfrozen).

**Steps** (on the phone, once):

1. Settings -> Apps -> Tailscale -> App battery usage -> **Unrestricted**.
2. Settings -> Network & internet -> VPN -> Tailscale -> enable **Always-on
   VPN**. Leave **Block connections without VPN** off: it locks the phone out
   of the network whenever the tunnel cannot come up.
3. Settings -> Apps -> ntfy -> App battery usage -> **Unrestricted**. The phone
   subscribes to the external ntfy.sh topic, so alerts arrive even when the
   tunnel is down.
4. Tailscale -> Settings -> turn **"Use Tailscale DNS" off**. The phone must
   not depend on the app's resolver, which dies whenever the app freezes.
5. Settings -> Network & internet -> **Private DNS** -> "Private DNS provider
   hostname" -> `dns.adguard-dns.com`. That keeps ad blocking on every network
   without involving Tailscale. Where a network blocks DNS-over-TLS (port 853),
   fall back to **Automatic** so lookups still resolve.

**Verify** from m920q:

```bash
journalctl -u tailscale-peer-monitor -f     # one line per transition
systemctl list-timers tailscale-peer-monitor.timer   # 30 s interval
```

The monitor probes every 30 s and reports an outage after two failures, so a
drop is alerted within a minute. It classifies the failure from the control
plane's own view: **wedged** (peer still Online -> the app is frozen; open
Tailscale to restore the tunnel) or **offline** (peer also Offline -> no
internet, or the client is not running). Alerts go to the external ntfy.sh
topic first, so they do not depend on the phone's tunnel; delivery is assumed,
because the only proof would be an ack from the phone and there is none.

With "Use Tailscale DNS" off, the phone's own resolution is independent of the
tunnel: `ping example.com` and `ping m920q` keep working while the monitor shows
the peer wedged.

**Ad-blocking scope.** AdGuard (LAN `192.168.178.2`, tailnet `100.105.37.12`)
and AdGuard DNS block third-party ad and tracker domains. They cannot block ads
served from the same domains as the content - the YouTube and Instagram in-app
ads are the common cases - because there is no separate domain to block; those
need client-side tools (ReVanced, a browser with uBlock Origin). AdGuard's
blocklists and DNSSEC validation are declared in
`modules/system/homelab/adguardhome.nix`.

**Rejected alternative.** Running `tailscaled` inside `droid/` (nix-on-droid).
Android grants no TUN device without root, so it would run in
userspace-networking mode and expose only a SOCKS5/HTTP proxy that every client
must opt into; Termux is also killed without a wake lock. It would not restore
MagicDNS or ntfy delivery and would duplicate the app's VPN. The nix-on-droid
environment stays scoped to the terminal workflow (ssh, mosh, zellij).

### SSH access to the phone

`droid/default.nix` serves sshd from inside the nix-on-droid environment, so the
tailnet reaches the phone like any other host rather than only phone-to-homelab.
It listens on 8022 (Android reserves ports below 1024 for root) and logs in as
`nix-on-droid`, the environment's single account. `~/.ssh/authorized_keys` is
written from the same key list the NixOS hosts authorize
(`lib/ssh-keys.nix`), and the host key is generated once under `~/sshd` and kept
across switches.

From a fleet host, the `Host pixel` entry in `modules/home/tui/git.nix` covers
it:

```bash
ssh pixel        # MagicDNS pixel-9a, port 8022
```

nix-on-droid has no service manager, and its boot receiver only resets shell
counters (the `~/.termux/boot` hook belongs to the separate Termux:Boot plugin,
which does not apply to `com.termux.nix`), so sshd is started by hand and runs
in the foreground while the app holds a wake lock:

```bash
sshd-start       # takes termux-wake-lock, then execs sshd -D on 8022
```

`sshd-start` is idempotent (it returns immediately when 8022 is already
listening), so a repeat run or a shell hook is harmless. It dies with the app: a
reboot, an app eviction, or Android's phantom-process trimming ends it, and
reconnecting means opening the app and running `sshd-start` again. The phone
also has to be on the tailnet for `pixel-9a` to resolve. The homelab-to-phone
direction is best-effort by construction; the phone-to-homelab direction does
not depend on it.

The nix profile is on `PATH` in non-interactive sessions too (fish `shellInit`
in `droid/home.nix`), so `ssh pixel sshd-start` works without an interactive
shell — sshd runs `fish -c <cmd>` for a remote command, which reads
`config.fish` but skips `~/.profile` and the session init.

### Rebuilding the phone

`nix-on-droid switch` has to resolve its flake reference: run it from a clone
(`cd ~/nixos && nix-on-droid switch --flake .#phone`) or without one
(`nix-on-droid switch --flake github:FelixSchausberger/nixos#phone`). Both fetch
flake inputs over the network, so a broken resolver aborts the switch with
"Resolving timed out after 5000 milliseconds".

nix-on-droid is rootless — `/etc/resolv.conf` cannot be edited and `sudo` does
not exist — so the forced resolver in `droid/default.nix` carries
`options timeout:1 attempts:1`: a blackholed MagicDNS address then costs about a
second instead of stalling past the fetch timeout. To bootstrap a phone whose
config predates that line, override the resolver options for the one command:

```bash
cd ~/nixos
RES_OPTIONS="timeout:1 attempts:1" nix-on-droid switch --flake .#phone
```

## Jellyfin metadata savers

**Symptom.** `jellyfin.service` logs `Access to the path
'/per/mnt/data/media/music/<album>/album.nfo' is denied`, about nine events a
week.

**Diagnosis.** The media tree grants `jellyfin:r-x` by design
(`modules/system/homelab/jellyfin.nix`), but the Music library has the NFO
metadata saver enabled, so Jellyfin tries to write `album.nfo` into the album
directories.

**Fix** (preferred; keeps the library read-only). Jellyfin → Dashboard →
Libraries → Music → disable the **NFO** metadata saver and **Save artwork into
media folders**. Keep reading NFOs enabled if existing files should be honoured;
metadata then lives in Jellyfin's own state directory.

**Alternative** (let Jellyfin own the NFOs): grant write in the media ACL —
change `u:jellyfin:rX` to `u:jellyfin:rwX` in the media-root ACL in
`modules/system/homelab/jellyfin.nix`. That is a repository change; the module is
the authoritative place, not the live filesystem.

**Verify.** The `is denied` count stops growing after the next library scan.

## PostgreSQL collation version mismatch

**Symptom.** Every database connection logs `WARNING: database "<db>" has a
collation version mismatch`; this flooded the journal (~27k lines a week) until
2026-10-13.

**Cause.** The cluster was created under one glibc collation version and the
system moved on (2.42 → 2.44). It returns after any glibc or nixpkgs bump and
needs the same one-off treatment.

**Steps:**

```bash
sudo -u postgres psql -Atc \
  "SELECT datname, datcollversion FROM pg_database ORDER BY datname"
# For every database whose datcollversion differs from the system's:
sudo -u postgres psql -d <db> -c "REINDEX DATABASE \"<db>\""
sudo -u postgres psql -c "ALTER DATABASE \"<db>\" REFRESH COLLATION VERSION"
```

REINDEX first (rebuilds indexes under the new collation), then REFRESH (records
the new version and stops the warning). `template1` matters too: it is the
template for future databases.

## AMT out-of-band console (ME-side)

**Symptom.** `amtterm-m920q` hangs on connect and `16994`/`16995` are closed
from the LAN, so there is no console (SOL) or KVM to the m920q while the host is
down.

**Cause.** The ME ships with the redirection listener off, so SOL and KVM never
listen even though the MEBx features are enabled. This is a device-side setting
the flake cannot manage, and an ME reset or a firmware update clears it.

**Fix** (from the m920q, where WS-Man is reachable through the host's LMS relay;
both calls authenticate with the AMT password):

1. Enable the redirection listener — `Put` on `AMT_RedirectionService` with
   `ListenerEnabled = true`.
2. Enable KVM — `RequestStateChange` on `CIM_KVMRedirectionSAP` with
   `RequestedState = 2`.

Both are persistent ME settings and survive host reboots.

**Verify** from a LAN host other than the m920q (the ME and the host share one
MAC, so host-to-ME is a dead end):

```bash
amtterm-m920q                       # expect the m920q ttyS0 login prompt
for p in 16993 16995; do nc -z -w3 192.168.178.10 $p; done   # both open
```

**Remote (off-LAN) SOL and KVM.** Both work over the WAN through the FRITZ!Box
DNAT — the rules resolve against the `landevice3256` record's permanent IPv4,
which must stay `192.168.178.10` (the ME). From any host holding the AMT CA:

```bash
AMT_PASSWORD=... amtterm -C /tmp/amt_ca.crt -u admin "<WAN IPv4>" 16995
```

Verified 2026-10-27: a full `amtterm` session over the WAN IP returned
`CONNECT -> AUTH -> INIT_SOL -> RUN_SOL` (`serial-over-lan redirection ok`),
and a second session over the LAN IP confirmed the same. The desktop-as-jump-
host framing is obsolete; it remains a convenience for a fast LAN session after
a WOL wake.

**Router record binding (2026-10-27 incident).** When the ME became
ARP-silent at a MEBx exit, the FRITZ!Box rebound the record's permanent IPv4
to `192.168.178.2` (the host), and every AMT DNAT delivered to a host port
that listens on nothing — WAN and hairpin went dark while WS-Man over the LMS
relay kept working, with no alert. Recovery was a UI re-assign of the
permanent IPv4 back to `.10` (Heimnetz → the `m920q-amt` device →
IPv4-Einstellungen); it restored both WAN ports instantly. A helper remark:
a second device record cannot be created (shared MAC in use), so the single
record's binding is the one thing to keep straight; the `prometheus` TR-064
user cannot read or write the forward table, so edits happen in the router UI.
Monitoring: the `amt_tcp` blackbox probe (job `blackbox-amt`, in
`monitoring.nix`, on the m920q) probes `116.204.198.109:16995` and
`:16993` through the same rule resolution and fires the `AmtWanDown` alert
with the recovery instructions in its description.

Probing a share wake the host after about two minutes (see
[Intel AMT Remote Management](Intel-AMT-Remote-Management), Behavior in S5).

## Checked, no action

| Item | Finding |
| --- | --- |
| Fritz!Box PCP | `tailscaled` logs `portmapper: failed to get PCP mapping` every 5 min (~440 a week). PCP is disabled on the FRITZ!Box, but UPnP answers and m920q advertises a stable `<WAN IPv4>:41641` with external port equal to internal, consistent with the static UDP 41641 forward working. Enabling PCP would only silence the line. The exporter credentials cannot read the FRITZ!Box forward table: `GetGenericPortMappingEntry` returns 713 and the TR-064 port-mapping actions are rejected. |
| Redis authentication warning | Both instances are unix-socket-only (`/run/redis-{immich,nextcloud}/redis.sock`); silencing needs `requirepass` plus client rewiring, for two lines a boot. |
| Intel LMS `failed to open hosts file` / `iamt_watchdog` | Vendored Debian binary against a read-only `/etc/hosts` and an unprovisioned AMT watchdog; seven lines a boot. |
| ACPI BIOS errors, `spi-nor supply vcc not found` | Firmware and kernel; recorded regardless of loglevel. A BIOS update would not remove the spi-nor line. |
| systemd `Failed to adjust io pressure threshold` | User manager, benign. |
| tailscaled `http: proxy error: context canceled` | Its own HTTP proxy reporting a client abort. |
| determinate-nixd `Unparsed Nix daemon log line` | About 3k a week, internal to determinate-nixd, no configuration lever. Worth watching upstream. |

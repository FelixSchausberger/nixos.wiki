# Manual Follow-Ups

Settings and one-off repairs that live outside the flake: device configuration
the repository cannot manage declaratively, plus problems that are expected to
recur. Each entry gives the symptom, why it matters, and the steps.

## Phone (pixel-9a) tailnet reliability

**Symptom.** `tailscale-peer-monitor` on m920q records multi-minute phone
outages (5240 s on 2026-10-12, 836 s on 2026-10-13) and m920q's ntfy instance
reports `ntfy_subscribers_total 0`, so alerts reach the homelab but not the
phone.

**Diagnosis.** The phone's node key never expires (`KeyExpiry: null`), m920q's
daemon and NAT mapping are healthy, and no peer advertises exit-node capability,
so this is not homelab-side routing or DNS: the phone's Tailscale daemon is gone
(the control plane also reports it offline) and only an app restart brings it
back. Two open upstream defects match exactly: tailscale/tailscale#15736
("Android 15: Always on VPN drops after 30-120 minutes", open) and Google
issuetracker 421945090 (Android 15 `ConnectivityService` data-stall
re-evaluation drops the tunnel while the UI still shows connected). The flake
cannot fix either.

**Separate, unresolved.** Enabling Tailscale on the phone is also reported to
kill its internet entirely, which is why it currently stays off. The classic
cause (a tailnet *Override local DNS* pointing at an unreachable global
nameserver) does *not* apply here: `tailscale debug netmap` shows the tailnet
has no global nameservers and routes only `.ts.net` through Tailscale's own
resolvers, and no peer offers an exit node. Root-causing this needs phone-side
evidence (`adb logcat` while toggling the VPN, plus `tailscale netcheck` from
the phone) and is the subject of the open transport investigation.

**Steps** (on the phone, once):

1. Settings → Apps → Tailscale → App battery usage → **Unrestricted**.
2. Settings → Network & internet → VPN → Tailscale → enable **Always-on VPN**.
   Android then holds and restarts the VpnService across Doze, network changes
   and reboots. Leave **Block connections without VPN** off: it locks the phone
   out of the network whenever the tunnel cannot come up.
3. Settings → Apps → ntfy → App battery usage → **Unrestricted**; without it the
   subscription is dropped and the subscriber gauge stays at 0.
4. For both apps, allow background data under Mobile network and Wi-Fi, and
   disable "Pause app activity if unused" where the firmware offers it.

**Verify** from m920q:

```bash
journalctl -u tailscale-peer-monitor -f   # expect "reachable", not "probe failed"
curl -s http://127.0.0.1:2586/metrics | grep ^ntfy_subscribers   # expect >= 1
```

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

**Remote (off-LAN) SOL and KVM.** SOL and KVM are LAN-only in practice: the ME's
redirection listener (`16995`) answers LAN peers but not WAN-sourced
connections, so the FRITZ!Box `16995` rule does not deliver them. Reach them
through a LAN jump host instead — wake the desktop if it is asleep, then run
`amtterm-m920q` there over the tailnet.

The router record (`landevice3256`, `m920q-amt`) carries three IPv4 rules; two
are dead weight: `41973 -> 16992` targets the port AMT 12 dropped, and
`16995 -> 16995` never completes from the WAN. Only `16993 -> 16993` (the
management UI) is useful. The record already carries the host and ME identity
and a second record cannot be created (the MAC and IP are in use); the
exporter's TR-064 user cannot read or write the forward table, so edits happen
in the router UI (Heimnetz → Netzwerk → the m920q → Portfreigaben). Probing a
share wakes the host after about two minutes.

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

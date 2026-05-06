# Emergency Recovery

Complete system recovery procedures and troubleshooting guide.

## Overview

The system integrates systemd-based emergency recovery with automated detection and simplified shell access. Recovery mechanisms are layered to handle different failure scenarios.

## Emergency Mode

### Quick Access

```bash
# Check current emergency status
emergency-status

# Display recovery documentation
emergency-help

# Enter emergency mode
sudo systemctl emergency

# Exit emergency mode
sudo systemctl default
```

### Emergency Mode Features

When in emergency mode:
- Minimal services running
- Root filesystem mounted
- Network available
- Full root access
- Shell integrations disabled (no Zellij, simplified Fish)

### When to Use Emergency Mode

Enter emergency mode when:
- System configuration breaks shell startup
- Zellij or terminal multiplexer loops
- Fish shell fails to initialize
- Need minimal environment for repairs
- Testing configuration changes safely

## Boot Recovery Options

### Kernel Parameters

Add these parameters at boot time (GRUB menu, 'e' to edit):

**Rescue Mode:**
```
systemd.unit=rescue.target
```
- Starts minimal services
- Single-user mode
- Network available
- Suitable for most recovery tasks

**Emergency Mode:**
```
systemd.unit=emergency.target
```
- Only root filesystem mounted
- Minimal services
- No network by default
- For severe system issues

**Direct Shell Access:**
```
init=/bin/bash
```
- Last resort option
- No systemd
- No services
- Requires manual filesystem mounting

### GRUB Recovery Entry

The bootloader includes recovery entries:
- Select "Emergency Mode" from GRUB menu
- Select "Rescue Mode" for single-user mode
- Both entries automatically set appropriate kernel parameters

## Deep Recovery (Complete Lockout)

When locked out completely with only `/bin/sh` access.

### Access Basic Tools

```bash
# Navigate using Nix store paths
/nix/store/*coreutils*/bin/ls
/nix/store/*coreutils*/bin/cd /etc/nixos

# Move problematic configuration
/nix/store/*coreutils*/bin/mv config.nix config.nix.backup
```

### Start Clean Shell

```bash
# Start bash with no configuration
/nix/store/*bash*/bin/bash --noprofile --norc

# Or use clean environment
env -i PATH=/run/current-system/sw/bin bash --noprofile --norc
```

### Temporary Package Access

```bash
# Access tools not in current system
nix-shell -p procps coreutils findutils

# Within nix-shell, all packages available
# Exit when done
```

## Common Recovery Scenarios

### Fish Shell Startup Failure

**Symptom:** Fish exits immediately or shows errors

**Solutions:**

```bash
# Method 1: Start with no configuration
fish --no-config

# Method 2: Test fish configuration
fish -c 'exit'
# Should exit cleanly with code 0

# Method 3: Check configuration syntax
fish --no-config -c 'source ~/.config/fish/config.fish'

# Method 4: Switch to bash temporarily
chsh -s /bin/bash
```

**Prevention:**
- Test configuration changes in `fish --no-config` first
- Use emergency mode for testing major changes
- Keep backup of working configuration

### Zellij Configuration Errors

**Symptom:** Zellij fails to parse config or crashes on startup

**Solutions:**

```bash
# Method 1: Check configuration
zellij setup --check

# Method 2: Backup and remove config
mv ~/.config/zellij/config.kdl ~/.config/zellij/config.kdl.backup

# Method 3: Use default configuration
zellij --config-dir /tmp

# Method 4: Test with clean config
mkdir /tmp/zellij-test
zellij --config-dir /tmp/zellij-test
```

**Prevention:**
- Validate KDL syntax before deploying
- Test in temporary directory first
- Keep backup of working configuration

### Infinite Shell Loops

**Symptom:** Shell keeps restarting or switching between shells

**Solutions:**

```bash
# Method 1: Break loop with emergency mode
sudo systemctl emergency

# Method 2: Kill problematic processes
pkill -f fish
pkill -f zellij

# Method 3: Use clean environment
env -i bash --noprofile --norc

# Method 4: Boot to rescue mode
# Add to kernel params: systemd.unit=rescue.target
```

**Diagnosis:**
```bash
# Check for exec loops in shell configs
grep -r "exec" ~/.config/fish/
grep -r "exec" ~/.bashrc

# Monitor process spawning
watch -n 0.1 'ps aux | grep -E "fish|zellij|bash"'
```

### Missing Commands

**Symptom:** Essential commands (pgrep, timeout, etc.) not found, `/run/current-system/sw/bin` missing or incomplete

**Solutions:**

```bash
# Use alternative commands
# Instead of pgrep:
ps aux | grep process_name

# Instead of timeout:
# Skip timeout-based checks or use manual testing

# Install missing tools temporarily
nix-shell -p procps coreutils util-linux

# Add permanently to configuration
environment.systemPackages = with pkgs; [
  procps
  util-linux
];
```

**WSL-Specific Missing Commands:**

When `/run/current-system/sw/bin` is missing or incomplete in WSL:

```bash
# Method 1: Use Nix store paths directly
/nix/store/*coreutils*/bin/ls
/nix/store/*coreutils*/bin/mv
/nix/store/*bash*/bin/bash

# Method 2: Find specific tool in nix store
ls /nix/store/ | grep coreutils
# Use the full path from output

# Method 3: Temporarily install WSL utilities
nix-shell -p wslu wsl-open

# Example: Installing wslu for wslpath command
nix-shell -p wslu
wslpath -w /per/etc/nixos  # Convert Linux to Windows path

# Method 4: Add permanently to configuration
environment.systemPackages = with pkgs; [
  wslu          # WSL utilities (wslpath, etc.)
  wsl-open      # Open files with Windows applications
];
```

**Recovery PATH Setup:**

```bash
# Restore minimal PATH when missing
export PATH=/run/current-system/sw/bin:/usr/bin:/bin

# Or use absolute nix store paths
export PATH=/nix/store/*coreutils*/bin:/nix/store/*bash*/bin

# Verify PATH works
command -v ls
command -v bash
```

### Configuration Build Failures

**Symptom:** `nixos-rebuild` fails with errors

**Solutions:**

```bash
# Method 1: Check flake syntax
nix flake check

# Method 2: Show detailed error trace
sudo nixos-rebuild switch --flake . --show-trace

# Method 3: Test specific host configuration
nix build .#nixosConfigurations.hostname.config.system.build.toplevel

# Method 4: Revert to previous generation
sudo nixos-rebuild switch --rollback
```

**Recovery:**
```bash
# List available generations
sudo nix-env --list-generations --profile /nix/var/nix/profiles/system

# Boot into previous generation
# Select from GRUB menu
# Or set default:
sudo /nix/var/nix/profiles/system-{generation}-link/bin/switch-to-configuration boot
```

## Complete Recovery Workflow

Step-by-step recovery from severe failure.

### Step 1: Access Shell

```bash
# Boot to rescue mode
# Add kernel parameter: systemd.unit=rescue.target

# Or access basic shell
/bin/sh
```

### Step 2: Navigate to Configuration

```bash
# Using Nix store tools if needed
/nix/store/*coreutils*/bin/cd /etc/nixos

# Or if PATH works
cd /etc/nixos
```

### Step 3: Start Clean Environment

```bash
# Clean bash shell
/nix/store/*bash*/bin/bash --noprofile --norc

# Set minimal PATH
export PATH=/run/current-system/sw/bin
```

### Step 4: Check System Status

```bash
# Verify emergency mode status
emergency-status

# Check systemd state
systemctl status

# Check filesystem mounts
mount | grep /per
mount | grep /nix
```

### Step 5: Validate Configuration

```bash
# Test flake syntax
nix flake check

# Identify configuration errors
# Fix issues in configuration files
```

### Step 6: Deploy Fix

```bash
# Test configuration (temporary)
sudo nixos-rebuild test --flake .

# If successful, make permanent
sudo nixos-rebuild switch --flake .

# Or use previous generation if fix fails
sudo nixos-rebuild switch --rollback
```

### Step 7: Verify Functionality

```bash
# Test new shell session
fish -c 'exit'
# Should exit cleanly

# Check emergency mode detection
emergency-status

# Verify services
systemctl status
```

### Step 8: Exit Recovery

```bash
# Exit emergency mode
sudo systemctl default

# Or reboot to normal system
sudo reboot
```

## Prevention Strategies

### Configuration Validation

Before deploying changes:

```bash
# Always run flake check
nix flake check

# Test in emergency mode
emergency-status

# Build without switching
sudo nixos-rebuild build --flake .

# Test temporarily first
sudo nixos-rebuild test --flake .
```

### Incremental Changes

Best practices:
- Make one change at a time
- Test each change before committing
- Keep backups of working configurations
- Use version control (git) for all changes
- Document why changes were made

### Emergency Mode Testing

Regularly test emergency mechanisms:

```bash
# Test emergency mode activation
sudo systemctl emergency

# Try shell functions
exec fish
# Should skip Zellij and complex configs

# Test clean shell fallbacks
bash --noprofile --norc
fish --no-config

# Exit back to normal
sudo systemctl default
```

### Backup Strategy

Maintain recovery options:
- Keep working configuration in git
- Tag stable releases
- Document breaking changes
- Test rollback procedures
- Keep bootable recovery media

## Advanced Recovery

### Manual Filesystem Repair

```bash
# Boot to emergency mode
# systemd.unit=emergency.target

# Check filesystem
fsck /dev/sdX1

# For ZFS:
zpool scrub poolname
zpool status poolname

# Repair if needed
zpool clear poolname
```

### Bootloader Repair

```bash
# Mount filesystems
mount /dev/sdX1 /mnt
mount --bind /dev /mnt/dev
mount --bind /proc /mnt/proc
mount --bind /sys /mnt/sys

# Chroot into system
chroot /mnt

# Reinstall bootloader
grub-install /dev/sdX
nixos-rebuild switch --install-bootloader

# Exit and reboot
exit
umount -R /mnt
reboot
```

### ZFS Pool Recovery

```bash
# Import pool forcefully
zpool import -f poolname

# Check pool status
zpool status poolname

# Recover from degraded state
zpool clear poolname

# Scrub for errors
zpool scrub poolname

# Monitor scrub progress
watch zpool status poolname
```

### Network Recovery

```bash
# In emergency mode, start NetworkManager
systemctl start NetworkManager

# Connect to WiFi
nmcli device wifi connect "SSID" password "PASSWORD"

# Or configure manually
ip link set dev eth0 up
dhclient eth0
```

## Recovery Tools Reference

### System Tools

- `systemctl` - Service and target management
- `emergency-mode-check` - Detect emergency mode
- `emergency-status` - Show emergency status
- `emergency-help` - Display recovery help

### Shell Tools

- `bash --noprofile --norc` - Clean bash shell
- `fish --no-config` - Clean fish shell
- `env -i` - Clean environment

### NixOS Tools

- `nixos-rebuild` - System configuration
- `nixos-enter` - Enter mounted NixOS installation
- `nix-shell -p` - Temporary packages
- `nix flake check` - Validate configuration

### Filesystem Tools

- `zpool` - ZFS pool management
- `zfs` - ZFS dataset management
- `mount` - Filesystem mounting
- `fsck` - Filesystem check/repair

### Diagnostic Tools

- `systemctl status` - Service status
- `journalctl` - System logs
- `dmesg` - Kernel messages
- `ps aux` - Process listing

## WSL-Specific Recovery

### Overview

NixOS on WSL has unique recovery challenges due to:
- Windows-managed boot process (no GRUB access)
- Root shell PATH initialization issues
- Fish plugin dependencies on coreutils
- Zellij auto-start complications

### Critical: Total WSL Lockout

When WSL won't open at all or hangs indefinitely.

#### Emergency Access from Windows

From Windows PowerShell or Command Prompt, access WSL without normal initialization:

```powershell
# Method 1: Root access with clean bash (recommended for severe failures)
wsl --distribution NixOS --user root --exec /bin/bash --noprofile --norc

# Method 2: Direct bash access as normal user (bypasses all configs)
wsl -d NixOS --exec /run/current-system/sw/bin/bash --noprofile --norc

# Method 3: Use emergency shell wrapper
wsl -d NixOS --exec /run/current-system/sw/bin/wsl-emergency-shell

# Method 4: Manual PATH setup
wsl -d NixOS --exec env PATH=/run/current-system/sw/bin:/usr/bin:/bin /run/current-system/sw/bin/bash --noprofile --norc
```

**When to use root access:**
- Normal user shell completely broken
- File permission issues preventing repairs
- Need to modify system files in `/etc`
- Building NixOS configuration as root required

If these commands hang, proceed to absolute path recovery.

#### Absolute Path Recovery

When even basic shells fail, use absolute paths to Nix store:

```bash
# Find coreutils in nix store
ls /nix/store/*coreutils*/bin/

# Use absolute paths for recovery
/nix/store/XXXXXXXXX-coreutils-9.X/bin/ls
/nix/store/XXXXXXXXX-coreutils-9.X/bin/mv ~/.config/fish ~/.config/fish.backup
/nix/store/XXXXXXXXX-coreutils-9.X/bin/mv ~/.config/zellij ~/.config/zellij.backup
```

### Common WSL Failure Scenarios

#### Fish Plugin Failures

**Symptom:** WSL hangs, fish shell won't start, "Command not found: sort" errors

**Root Cause:** Fish plugins (especially `fish-you-should-use`) require utilities like `sort` that may not be in PATH for WSL root shells.

**Recovery:**

```bash
# Access bash without config
wsl --exec /run/current-system/sw/bin/bash --noprofile --norc

# Fix PATH for current session
export PATH=/run/current-system/sw/bin:/usr/bin:/bin:$PATH

# Disable broken fish config
mv ~/.config/fish ~/.config/fish.backup

# Enable emergency bypass
touch ~/.config/fish/EMERGENCY_MODE_ENABLED

# Rebuild with fixes
sudo nixos-rebuild switch --flake /per/etc/nixos
```

**Prevention:** The fish configuration now includes automatic PATH validation and emergency mode bypass.

#### PATH Initialization Issues

**Symptom:** Commands not found despite PATH being set

**Root Cause:** WSL root shells wrapped by Nix bash without proper PATH contents.

**Diagnosis:**

```bash
# Check PATH
echo $PATH

# Verify core utilities
command -v ls
command -v sort
command -v grep
```

**Recovery:**

```bash
# Prepend system paths
export PATH=/run/current-system/sw/bin:$PATH

# Test utilities available
ls -la
sort --version
```

#### Zellij Auto-Start Loops

**Symptom:** Shell keeps restarting, can't get to prompt

**Root Cause:** Zellij auto-start in broken environment.

**Recovery:**

```bash
# Disable emergency mode first
touch ~/.config/fish/EMERGENCY_MODE_ENABLED

# Then fix zellij config
mv ~/.config/zellij ~/.config/zellij.backup
```

**Prevention:** Zellij auto-start now includes pre-flight checks for PATH, coreutils, and root user detection.

#### WSL Safe Mode Recovery

**Symptom:** WSL detects corruption and boots into "Safe Mode", disabling systemd and many features

**Root Cause:** WSL detected filesystem corruption, configuration errors, or activation failures and automatically disabled advanced features for recovery.

**Indicators:**
- WSL starts but systemd services unavailable
- Messages about "Safe Mode" in logs
- `/etc/wsl.conf` contains `systemd=false` automatically
- Services fail to start even with manual commands

**Recovery:**

```bash
# Step 1: Access WSL in safe mode (from Windows PowerShell)
wsl --distribution NixOS --user root --exec /bin/bash --noprofile --norc

# Step 2: Create or fix /etc/wsl.conf with systemd disabled
cat > /etc/wsl.conf << 'EOF'
[boot]
systemd=false
EOF

chmod 644 /etc/wsl.conf

# Step 3: Shutdown WSL completely (from Windows PowerShell)
wsl --shutdown

# Step 4: Restart WSL (from Windows PowerShell)
wsl -d NixOS

# Step 5: Fix underlying issues (inside WSL)
# Repair configuration, fix broken packages, etc.

# Step 6: Re-enable systemd once stable
cat > /etc/wsl.conf << 'EOF'
[boot]
systemd=true
EOF

# Step 7: Shutdown and restart again
# From Windows PowerShell:
wsl --shutdown
wsl -d NixOS
```

**Important Notes:**
- Only re-enable `systemd=true` after confirming system stability
- Test with `systemd=false` first to isolate issues
- WSL may automatically disable systemd during severe failures
- Check journalctl logs before re-enabling: `journalctl -xe`

### WSL Root Access

Building NixOS configurations as root requires special considerations:

```bash
# Change ownership to root for flake operations
sudo chown -R root:root /per/etc/nixos

# Build configuration
sudo nixos-rebuild switch --flake /per/etc/nixos

# Return ownership to user
sudo chown -R schausberger:users /per/etc/nixos
```

**Note:** File ownership issues can cause Git warnings during flake evaluation.

### Filesystem Mount Issues

**Symptom:** Activation hangs on "Waiting for /run/current-system/sw/bin" or `mount -a` fails

**Root Cause:** Broken `/etc/fstab` entries, missing mount points, or WSL mount system corruption.

#### Read-Only Filesystem

When filesystem is mounted read-only and prevents changes:

```bash
# Remount root filesystem read/write
mount -o remount,rw /

# Verify mount status
mount | grep "on / "
# Should show "rw" not "ro"
```

#### Broken /etc/fstab

When `mount -a` fails during activation:

```bash
# Method 1: Backup and disable fstab
mv /etc/fstab /etc/fstab.bak
touch /etc/fstab

# Method 2: Check what's failing
cat /etc/fstab
# Look for invalid mount points or missing devices

# Method 3: Test individual mounts
mount -a -v
# Shows which mount fails
```

#### Missing /run Directory

When `/run/current-system/sw/bin` unavailable due to missing /run mount:

```bash
# Create /run directory
mkdir -p /run

# Mount tmpfs on /run
mount -t tmpfs tmpfs /run

# Verify mount
mount | grep /run
# Should show: tmpfs on /run type tmpfs

# Now retry activation or manually activate (see Manual Activation section)
```

**Recovery Workflow:**

```bash
# Step 1: Ensure filesystem is writable
mount -o remount,rw /

# Step 2: Backup broken fstab
mv /etc/fstab /etc/fstab.broken
touch /etc/fstab

# Step 3: Create and mount /run if missing
mkdir -p /run
mount -t tmpfs tmpfs /run

# Step 4: Manually activate if needed (see Manual Activation Recovery)
# Or rebuild system once mounts working
sudo nixos-rebuild switch --flake /per/etc/nixos
```

### Manual Activation Recovery

**Symptom:** NixOS configuration builds successfully but activation fails or hangs

**Root Cause:** Broken systemd services, mount issues, or activation script failures.

**When to Use:**
- `nixos-rebuild switch` completes build but activation fails
- New generation exists in `/nix/store/` but not activated
- System boots but stuck on old generation

#### Find New Generation

```bash
# List recent NixOS system builds
ls -lt /nix/store/ | grep nixos-system | head -5

# Or use nix build to find path
nix build /per/etc/nixos#nixosConfigurations.hp-probook-wsl.config.system.build.toplevel
# Shows store path like: /nix/store/abc123...-nixos-system-hp-probook-wsl-24.11
```

#### Manual Activation Steps

```bash
# Step 1: Ensure /run exists and is mounted
mkdir -p /run
mount -t tmpfs tmpfs /run

# Step 2: Link new generation to /run/current-system
# Replace <nixos-system-...> with actual store path
ln -sfn /nix/store/<nixos-system-hash>-nixos-system-<hostname>-<version> /run/current-system

# Example:
# ln -sfn /nix/store/abc123xyz-nixos-system-hp-probook-wsl-24.11 /run/current-system

# Step 3: Run activation script
/run/current-system/bin/switch-to-configuration switch

# Or for testing (no boot changes):
/run/current-system/bin/switch-to-configuration test
```

#### Activation Troubleshooting

If activation fails with errors:

```bash
# Check activation script directly
cat /run/current-system/bin/switch-to-configuration

# Run activation with verbose output
bash -x /run/current-system/bin/switch-to-configuration switch

# Check systemd service status
systemctl status
systemctl list-units --failed

# View activation logs
journalctl -u nixos-activation -e
```

**Important Notes:**
- Manual activation doesn't update bootloader or systemd-boot entries
- Only use when automatic activation fails
- Verify generation hash matches your built configuration
- Use `test` mode first to verify configuration before `switch`

### Emergency Mode in WSL

WSL doesn't support traditional boot-time emergency mode, but provides alternatives:

```bash
# Create emergency bypass flag
touch ~/.config/fish/EMERGENCY_MODE_ENABLED

# Or system-wide
touch /tmp/.nixos-emergency-mode

# Remove when fixed
rm ~/.config/fish/EMERGENCY_MODE_ENABLED
rm /tmp/.nixos-emergency-mode
```

When emergency mode is enabled:
- Zellij auto-start disabled
- Fish starts with minimal configuration
- Shell integrations skipped
- Safe for testing fixes

### WSL Recovery Checklist

Complete recovery workflow for WSL boot failures.

**Important**: Before attempting recovery, ensure you have recent backups.

1. **Access Emergency Shell from Windows**
   ```powershell
   # From Windows PowerShell:
   wsl --distribution NixOS --user root --exec /bin/bash --noprofile --norc
   # Or as normal user:
   wsl -d NixOS --exec /run/current-system/sw/bin/bash --noprofile --norc
   ```

2. **Check and Fix Filesystem Mounts**
   ```bash
   # Ensure filesystem is writable
   mount -o remount,rw /

   # Create /run if missing
   mkdir -p /run
   mount -t tmpfs tmpfs /run

   # Backup broken fstab if mount issues
   mv /etc/fstab /etc/fstab.bak
   touch /etc/fstab
   ```

3. **Check WSL Safe Mode Status**
   ```bash
   # Check if WSL is in safe mode
   cat /etc/wsl.conf

   # If systemd=false, fix underlying issues first
   # Then re-enable systemd once stable
   ```

4. **Fix PATH**
   ```bash
   # Restore minimal PATH
   export PATH=/run/current-system/sw/bin:/usr/bin:/bin:$PATH

   # Or use nix store paths
   export PATH=/nix/store/*coreutils*/bin:$PATH
   ```

5. **Disable Broken Configs**
   ```bash
   mv ~/.config/fish ~/.config/fish.backup
   mv ~/.config/zellij ~/.config/zellij.backup
   ```

6. **Enable Emergency Mode**
   ```bash
   touch ~/.config/fish/EMERGENCY_MODE_ENABLED
   ```

7. **Fix Repository Ownership** (if building as root)
   ```bash
   sudo chown -R root:root /per/etc/nixos
   ```

8. **Rebuild System**
   ```bash
   # Standard rebuild
   sudo nixos-rebuild switch --flake /per/etc/nixos

   # Or manual activation if rebuild fails (see Manual Activation Recovery)
   ln -sfn /nix/store/<nixos-system-...> /run/current-system
   /run/current-system/bin/switch-to-configuration switch
   ```

9. **Restore Ownership**
   ```bash
   sudo chown -R schausberger:users /per/etc/nixos
   ```

10. **Verify Functionality**
    ```bash
    fish --version
    fish -c 'echo "Test successful"'
    systemctl status  # Verify systemd if enabled
    ```

11. **Re-enable systemd** (if disabled for safe mode)
    ```bash
    cat > /etc/wsl.conf << 'EOF'
    [boot]
    systemd=true
    EOF

    # From Windows PowerShell:
    wsl --shutdown
    wsl -d NixOS
    ```

12. **Remove Emergency Mode**
    ```bash
    rm ~/.config/fish/EMERGENCY_MODE_ENABLED
    ```

13. **Restore Configs** (if desired)
    ```bash
    mv ~/.config/fish.backup ~/.config/fish
    mv ~/.config/zellij.backup ~/.config/zellij
    ```

### WSL-Specific Prevention

The configuration includes WSL-specific safety mechanisms:

**PATH Validation** (`modules/home/shells/fish/default.nix`):
```fish
# Automatically fixes incomplete PATH
if not command -v ls >/dev/null 2>&1; or not command -v sort >/dev/null 2>&1
  set -gx PATH /run/current-system/sw/bin $PATH
end
```

**Emergency Mode Bypass**:
```fish
# Continues with minimal shell instead of exiting
if test -f ~/.config/fish/EMERGENCY_MODE_ENABLED
  return 0  # Not exit 0
end
```

**Zellij Pre-flight Checks**:
- Validates core utilities available
- Skips auto-start for root user
- Checks PATH completeness

### WSL Emergency Utilities

Available in `/run/current-system/sw/bin/`:

- `wsl-emergency-shell` - Minimal shell with automatic PATH setup
- `emergency-mode-check` - Detect emergency mode status
- `emergency-status` - Show current system status
- `emergency-help` - Display recovery help text

### WSL Recovery Resources

- [NixOS-WSL Troubleshooting](https://nix-community.github.io/NixOS-WSL/troubleshooting/recovery-shell.html)
- [Zellij Integration Guide](https://zellij.dev/documentation/integration.html)
- [Fish Shell Documentation](https://fishshell.com/docs/current/)

## Backup and Restore (WSL)

Use these commands when recovery requires restoring data from Windows-hosted backups.

### Run Backups

From Windows PowerShell:

```powershell
powershell -ExecutionPolicy Bypass -File "\\wsl.localhost\NixOS\per\etc\nixos\tools\scripts\WSL-Backup-Orchestrator.ps1"
```

From WSL (incremental only):

```bash
sudo wsl-backup
sudo wsl-backup-verify
```

### Restore Configuration Only

```bash
sudo rsync -aAXv /mnt/d/Backups/WSL-NixOS/incremental/<date>/per/etc/nixos/ /per/etc/nixos/
sudo chown -R schausberger:users /per/etc/nixos
sudo nixos-rebuild test --flake /per/etc/nixos
```

### Full Distribution Restore

From Windows PowerShell:

```powershell
wsl --shutdown
wsl --unregister NixOS
wsl --import NixOS C:\WSL\NixOS D:\Backups\WSL-NixOS\full\NixOS_<timestamp>.tar
```

### Backup Retention

- Keep at least 3 full exports.
- Keep at least 30 days of incremental snapshots.
- Run a monthly test restore to a temporary path.

## Additional Resources

- [Installation Guide](Installation) - Initial setup procedures
- [Secret Management](Secret-Management) - sops-nix recovery
- [NixOS Manual](https://nixos.org/manual/nixos/stable/) - Official documentation
- [systemd Documentation](https://www.freedesktop.org/software/systemd/man/) - Emergency targets

## Emergency Contacts

When all else fails:

- NixOS Community: [Discourse](https://discourse.nixos.org/)
- Matrix Chat: #nixos:matrix.org
- GitHub Issues: [Repository Issues](https://github.com/FelixSchausberger/nixos/issues)
- NixOS Wiki: [wiki.nixos.org](https://wiki.nixos.org/)

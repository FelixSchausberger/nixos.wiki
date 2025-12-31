# Backup and Recovery

Comprehensive backup and disaster recovery procedures for NixOS WSL2 systems.

## Overview

The backup system provides multi-layered protection:
- **Full WSL Distribution Exports**: Complete system snapshots (VHDX)
- **Incremental File Backups**: Daily rsync-based snapshots
- **Nix Store Metadata**: Generation tracking and package lists
- **Automated Verification**: Checksum validation and integrity testing
- **Flexible Restore**: Full system or selective file restoration

## Quick Start

### Running Backups

**From Windows PowerShell (Recommended):**

```powershell
# Full backup (export + incremental)
powershell -ExecutionPolicy Bypass -File "\\wsl.localhost\NixOS\per\etc\nixos\tools\scripts\WSL-Backup-Orchestrator.ps1"

# Incremental only (faster, skip full export)
powershell -ExecutionPolicy Bypass -File "\\wsl.localhost\NixOS\per\etc\nixos\tools\scripts\WSL-Backup-Orchestrator.ps1" -SkipExport

# Custom backup directory
powershell -ExecutionPolicy Bypass -File "\\wsl.localhost\NixOS\per\etc\nixos\tools\scripts\WSL-Backup-Orchestrator.ps1" -BackupDir "E:\WSL-Backups"
```

**Note:** The `-ExecutionPolicy Bypass` parameter is required because the script is not digitally signed. See [PowerShell Execution Policy Issues](#powershell-execution-policy-issues) in Troubleshooting if you encounter signing errors.

**From WSL (Simpler, recommended for daily backups):**

```bash
# Run incremental backup only (no full export, faster)
sudo wsl-backup

# Verify backup integrity
sudo wsl-backup-verify

# Restore files interactively
sudo wsl-restore
```

**Note:** Running from WSL performs only incremental backups (rsync). For full WSL distribution export (VHDX snapshot), use the PowerShell script from Windows. The PowerShell script requires WSL to be shut down, which may cause temporary service interruptions.

### Backup Locations

Default backup directory: `D:\Backups\WSL-NixOS`

**Directory Structure:**
```
D:\Backups\WSL-NixOS\
├── full/                          # Full WSL distribution exports
│   ├── NixOS_20250124_140530.tar  # Complete system snapshot
│   └── NixOS_20250123_140530.tar
├── incremental/                   # Daily rsync snapshots
│   ├── 20250124/                  # Date-based directories
│   │   ├── per/etc/nixos/         # NixOS configuration
│   │   ├── home/schausberger/     # User home directory
│   │   ├── etc/ssh/               # SSH configuration
│   │   ├── .manifest.json         # Backup metadata
│   │   └── .checksum              # SHA256 checksums
│   └── 20250123/
└── nix-metadata/                  # Nix store information
    └── 20250124/
        ├── store-paths.txt        # All store paths
        ├── installed-packages.txt # Package list
        └── generations.txt        # System generations
```

## Backup Components

### 1. Full WSL Distribution Export

Complete WSL distribution exported as tar archive.

**Characteristics:**
- Size: 5-20GB (compressed)
- Frequency: Daily (recommended) or weekly
- Retention: Last 3 backups by default
- Time: 5-15 minutes depending on system size

**Manual Export:**

```powershell
# From Windows PowerShell (WSL must be stopped)
wsl --shutdown
wsl --export NixOS D:\Backups\manual-export.tar
```

### 2. Incremental File Backups

Rsync-based snapshots of critical directories.

**Backed Up Directories:**
- `/per/etc/nixos` - NixOS configuration
- `/home/schausberger` - User home directory
- `/etc/ssh` - SSH keys and configuration
- `/etc/nixos` - Legacy NixOS configuration
- `/root` - Root user files

**Excluded Patterns:**
- `/tmp`, `/var/tmp`, `/run` - Temporary directories
- `/proc`, `/sys`, `/dev` - Virtual filesystems
- `/mnt` - Mount points
- `*.cache`, `.cache` - Cache directories
- `node_modules`, `.venv` - Development dependencies
- `.nix-*`, `result*` - Nix build artifacts

**Manual Incremental Backup:**

```bash
# From WSL
sudo /per/etc/nixos/tools/scripts/wsl-backup-hpprobook.sh backup
```

### 3. Nix Store Metadata

Lightweight metadata about installed packages and system state.

**Captured Information:**
- Store paths for current system
- Installed package list
- System generation history
- NixOS configuration hash

**Uses:**
- Verify package installations post-restore
- Audit system changes over time
- Identify missing packages after migration

## Configuration

### NixOS Module Configuration

Backup settings configured in `/per/etc/nixos/hosts/hp-probook-wsl/default.nix`:

```nix
modules.system.backup = {
  enable = true;
  backupDir = "D:/Backups/WSL-NixOS";

  retention = {
    fullBackups = 3;        # Keep last 3 full exports
    incrementalDays = 30;   # Keep 30 days of incremental backups
  };

  schedule = {
    enable = false;         # Use Windows Task Scheduler instead
    frequency = "daily";    # Systemd timer frequency (if enabled)
    time = "02:00";        # Backup time (if using systemd)
  };
};
```

### Runtime Configuration

Backup script configuration at `/etc/backup/wsl-backup.conf`:

```bash
# Backup destination (Windows path)
BACKUP_DIR_WINDOWS="D:/Backups/WSL-NixOS"

# Retention policy
KEEP_FULL_BACKUPS=3
KEEP_INCREMENTAL_DAYS=30

# Features
ENABLE_NOTIFICATIONS=true
VERIFY_BACKUPS=true
USE_COMPRESSION=true
COMPRESSION_LEVEL=6

# Nix store metadata
BACKUP_NIX_STORE_METADATA=true
```

Edit these values by rebuilding your NixOS configuration after modifying the module options.

## Scheduling Backups

### Windows Task Scheduler (Recommended)

Windows Task Scheduler provides reliable scheduling even when WSL is stopped.

**Setup Steps:**

1. **Open Task Scheduler**
   - Press `Win + R`, type `taskschd.msc`, press Enter

2. **Create Basic Task**
   - Click "Create Basic Task" in right panel
   - Name: "WSL NixOS Backup"
   - Description: "Daily backup of WSL NixOS distribution"

3. **Set Trigger**
   - Trigger: Daily
   - Start time: 2:00 AM
   - Recur every: 1 days

4. **Set Action**
   - Action: Start a program
   - Program/script: `powershell.exe`
   - Arguments:
     ```
     -ExecutionPolicy Bypass -File "\\wsl.localhost\NixOS\per\etc\nixos\tools\scripts\WSL-Backup-Orchestrator.ps1"
     ```
   - Start in: `\\wsl.localhost\NixOS\per\etc\nixos\tools\scripts\`

5. **Configure Conditions**
   - ✓ Start only if computer is on AC power
   - ✓ Wake computer to run task (optional)
   - ✗ Stop if computer switches to battery

6. **Configure Settings**
   - ✓ Allow task to be run on demand
   - ✓ Run task as soon as possible after scheduled start is missed
   - If task fails, restart every: 10 minutes
   - Attempt to restart up to: 3 times

7. **Security Options**
   - Run whether user is logged on or not: Yes
   - Run with highest privileges: Yes

**Manual Task Trigger:**

```powershell
# Run backup task immediately
schtasks /run /tn "WSL NixOS Backup"

# Check task status
schtasks /query /tn "WSL NixOS Backup" /fo list /v
```

### WSL Systemd Timer (Alternative)

Only works if WSL is running at scheduled time.

**Enable in NixOS Configuration:**

```nix
modules.system.backup.schedule = {
  enable = true;
  frequency = "daily";
  time = "02:00";
};
```

**Manual Timer Management:**

```bash
# Enable and start timer
sudo systemctl enable --now wsl-backup.timer

# Check timer status
sudo systemctl status wsl-backup.timer

# View next scheduled run
systemctl list-timers wsl-backup.timer

# Run backup immediately
sudo systemctl start wsl-backup.service

# View backup logs
journalctl -u wsl-backup.service -n 50
```

**Limitations:**
- Requires WSL to be running at scheduled time
- Cannot perform full WSL export while WSL is running
- Windows Task Scheduler recommended for production use

## Restore Operations

### Full System Restore

Complete WSL distribution restoration from tar archive.

**Prerequisites:**
- Backup tar file location
- Sufficient disk space (2x backup size)
- All WSL instances closed

**Restore Steps:**

```powershell
# From Windows PowerShell (elevated)

# Step 1: Shutdown WSL completely
wsl --shutdown

# Step 2: Unregister existing distribution (WARNING: DESTRUCTIVE)
# This deletes the current WSL instance
wsl --unregister NixOS

# Step 3: Import backup
wsl --import NixOS C:\WSL\NixOS D:\Backups\WSL-NixOS\full\NixOS_20250124_140530.tar

# Step 4: Set default user (optional)
# Create registry entry to set default user
$distroName = "NixOS"
$userName = "schausberger"
$regPath = "HKCU:\Software\Microsoft\Windows\CurrentVersion\Lxss"

# Find the distribution GUID
$guid = Get-ChildItem $regPath | Where-Object {
    (Get-ItemProperty $_.PSPath).DistributionName -eq $distroName
} | Select-Object -ExpandProperty PSChildName

if ($guid) {
    # Get user UID (usually 1000 for first user)
    $uid = 1000
    Set-ItemProperty -Path "$regPath\$guid" -Name DefaultUid -Value $uid
}

# Step 5: Start WSL and verify
wsl -d NixOS

# Step 6: Verify system state
wsl -d NixOS --exec sudo nixos-rebuild test --flake /per/etc/nixos
```

**Post-Restore Verification:**

```bash
# Inside WSL after restore

# Verify hostname
hostname

# Check NixOS version
nixos-version

# Verify user home directory
ls -la ~

# Test SSH keys
ls -la ~/.ssh/

# Verify Nix store
nix-store --verify --check-contents

# Check system generation
sudo nix-env --list-generations --profile /nix/var/nix/profiles/system
```

### Incremental File Restore

Selective file restoration from rsync snapshots.

**Interactive Restore:**

```bash
# From WSL
sudo wsl-restore

# Follow prompts to:
# 1. Select backup date
# 2. Confirm restore target
# 3. Review files to be restored
```

**Manual Selective Restore:**

```bash
# Restore specific directory
sudo rsync -aAXv \
    /mnt/d/Backups/WSL-NixOS/incremental/20250124/home/schausberger/.config/ \
    /home/schausberger/.config/

# Restore NixOS configuration only
sudo rsync -aAXv \
    /mnt/d/Backups/WSL-NixOS/incremental/20250124/per/etc/nixos/ \
    /per/etc/nixos/

# Restore with dry-run (preview changes)
sudo rsync -aAXvn \
    /mnt/d/Backups/WSL-NixOS/incremental/20250124/home/schausberger/ \
    /home/schausberger/
```

**Single File Restore:**

```bash
# Find file in backup
find /mnt/d/Backups/WSL-NixOS/incremental/*/home/schausberger -name "filename"

# Copy single file
cp /mnt/d/Backups/WSL-NixOS/incremental/20250124/home/schausberger/path/to/file \
   /home/schausberger/path/to/file
```

### Nix Configuration Restore

Restore NixOS configuration and rebuild system.

**Restore and Rebuild:**

```bash
# Step 1: Restore configuration
sudo rsync -aAXv \
    /mnt/d/Backups/WSL-NixOS/incremental/20250124/per/etc/nixos/ \
    /per/etc/nixos/

# Step 2: Restore ownership
sudo chown -R schausberger:users /per/etc/nixos

# Step 3: Validate configuration
cd /per/etc/nixos
nix flake check

# Step 4: Test configuration (temporary)
sudo nixos-rebuild test --flake .

# Step 5: Make permanent if successful
sudo nixos-rebuild switch --flake .

# Step 6: Verify packages from metadata
diff <(nix-env -q --installed | sort) \
     <(cat /mnt/d/Backups/WSL-NixOS/nix-metadata/20250124/installed-packages.txt | sort)
```

## Backup Verification

### Automated Verification

Backup integrity checked automatically after each backup.

**Verification Steps:**
1. Compare file count against manifest
2. Generate SHA256 checksums for all files
3. Log verification results
4. Alert on discrepancies

**Manual Verification:**

```bash
# Verify all backups
sudo wsl-backup-verify

# Verify specific backup
sudo /per/etc/nixos/tools/scripts/wsl-backup-hpprobook.sh verify

# Check verification logs
sudo tail -f /var/log/backup/wsl-backup.log | grep -i verify
```

### Checksum Validation

Validate backup integrity using stored checksums.

```bash
# Navigate to backup directory
cd /mnt/d/Backups/WSL-NixOS/incremental/20250124

# Verify checksums
sha256sum -c .checksum

# Generate new checksums
find . -type f ! -name '.checksum' ! -name '.manifest.json' \
    -exec sha256sum {} \; > .checksum.new

# Compare checksums
diff .checksum .checksum.new
```

### Test Restore

Periodically test restore procedures to ensure backup viability.

**Test Restore Workflow:**

```bash
# Create test restore directory
mkdir -p /tmp/restore-test

# Restore to test location
sudo rsync -aAXv \
    /mnt/d/Backups/WSL-NixOS/incremental/20250124/per/etc/nixos/ \
    /tmp/restore-test/

# Validate restored files
cd /tmp/restore-test
nix flake check

# Verify file count
find /mnt/d/Backups/WSL-NixOS/incremental/20250124/per/etc/nixos -type f | wc -l
find /tmp/restore-test -type f | wc -l

# Cleanup
rm -rf /tmp/restore-test
```

## Security Considerations

### Encryption

**Drive Encryption:**

```powershell
# BitLocker encryption for backup drive (Windows)
Enable-BitLocker -MountPoint "D:" -EncryptionMethod XtsAes256 -UsedSpaceOnly

# Verify encryption status
Get-BitLockerVolume -MountPoint "D:"
```

**File-Level Encryption:**

```bash
# Encrypt backup with GPG
gpg --symmetric --cipher-algo AES256 backup.tar

# Decrypt backup
gpg --decrypt backup.tar.gpg > backup.tar
```

### Access Control

**Backup Directory Permissions:**

```powershell
# Restrict backup directory access (Windows)
$backupDir = "D:\Backups\WSL-NixOS"
$acl = Get-Acl $backupDir

# Remove inherited permissions
$acl.SetAccessRuleProtection($true, $false)

# Grant access only to current user and SYSTEM
$rule1 = New-Object System.Security.AccessControl.FileSystemAccessRule(
    $env:USERNAME, "FullControl", "ContainerInherit,ObjectInherit", "None", "Allow"
)
$rule2 = New-Object System.Security.AccessControl.FileSystemAccessRule(
    "SYSTEM", "FullControl", "ContainerInherit,ObjectInherit", "None", "Allow"
)

$acl.SetAccessRule($rule1)
$acl.SetAccessRule($rule2)
Set-Acl -Path $backupDir -AclObject $acl
```

**WSL File Permissions:**

```bash
# Secure backup logs
sudo chmod 700 /var/log/backup
sudo chown root:root /var/log/backup

# Secure backup scripts
sudo chmod 755 /per/etc/nixos/tools/scripts/wsl-backup-hpprobook.sh
sudo chown root:root /per/etc/nixos/tools/scripts/wsl-backup-hpprobook.sh
```

### Secrets Management

**Critical Files to Backup:**

```bash
# sops-nix age keys
~/.config/sops/age/keys.txt

# SSH keys
~/.ssh/id_ed25519
~/.ssh/id_rsa

# GPG keys
gpg --export-secret-keys > ~/gpg-backup.asc
```

**Separate Secrets Backup:**

```bash
# Create encrypted secrets archive
tar czf - \
    ~/.config/sops/age/keys.txt \
    ~/.ssh/id_* \
    | gpg --symmetric --cipher-algo AES256 > secrets-backup.tar.gz.gpg

# Store on separate medium (USB, cloud, safe)
# DO NOT store with regular backups
```

### Off-Site Backups

**Cloud Storage:**

```powershell
# Sync to cloud storage (example: OneDrive)
robocopy D:\Backups\WSL-NixOS C:\Users\$env:USERNAME\OneDrive\WSL-Backups /MIR /Z /MT

# Sync to network share
robocopy D:\Backups\WSL-NixOS \\server\backups\WSL-NixOS /MIR /Z /MT
```

**Automated Cloud Sync:**

```powershell
# Add to Task Scheduler after backup task
# Create second task with trigger: "After backup task completes"
Start-Process robocopy -ArgumentList @(
    'D:\Backups\WSL-NixOS',
    'C:\Users\$env:USERNAME\OneDrive\WSL-Backups',
    '/MIR', '/Z', '/MT', '/LOG:D:\Backups\sync.log'
) -NoNewWindow -Wait
```

## Monitoring and Logging

### Backup Logs

**Log Locations:**

```bash
# WSL backup logs
/var/log/backup/wsl-backup.log

# PowerShell orchestrator logs
$env:TEMP\WSL-Backup-Logs\backup_TIMESTAMP.log
```

**Log Analysis:**

```bash
# View recent backup activity
sudo tail -f /var/log/backup/wsl-backup.log

# Search for errors
sudo grep -i error /var/log/backup/wsl-backup.log

# Backup statistics
sudo grep -i "Total size\|Total files" /var/log/backup/wsl-backup.log | tail -5

# Verify backup completion
sudo grep -i "Backup completed successfully" /var/log/backup/wsl-backup.log | tail -1
```

### Windows Notifications

Automatic notifications sent on backup completion or failure.

**Notification Types:**
- **Info**: Backup completed successfully
- **Warning**: Backup in progress, non-critical issues
- **Error**: Backup failed

**Custom Notifications:**

```powershell
# Send custom notification
Add-Type -AssemblyName System.Windows.Forms

$notification = New-Object System.Windows.Forms.NotifyIcon
$notification.Icon = [System.Drawing.SystemIcons]::Information
$notification.BalloonTipIcon = "Info"
$notification.BalloonTipText = "Custom backup notification"
$notification.BalloonTipTitle = "WSL Backup"
$notification.Visible = $True
$notification.ShowBalloonTip(5000)
```

### Email Alerts (Optional)

Configure email alerts for backup status.

**PowerShell Email Alert:**

```powershell
# Add to WSL-Backup-Orchestrator.ps1 after backup completion

$emailParams = @{
    To = "admin@example.com"
    From = "backup@example.com"
    Subject = "WSL Backup Status: $(Get-Date -Format 'yyyy-MM-dd')"
    Body = "Backup completed successfully.`n`nLog: $LogFile"
    SmtpServer = "smtp.example.com"
    Port = 587
    UseSsl = $true
    Credential = Get-Credential
}

Send-MailMessage @emailParams
```

## Troubleshooting

### Backup Script Not Found

```bash
# Verify script exists
ls -la /per/etc/nixos/tools/scripts/wsl-backup-hpprobook.sh

# Check permissions
stat /per/etc/nixos/tools/scripts/wsl-backup-hpprobook.sh

# Make executable
sudo chmod +x /per/etc/nixos/tools/scripts/wsl-backup-hpprobook.sh

# Verify shebang
head -1 /per/etc/nixos/tools/scripts/wsl-backup-hpprobook.sh
```

### Permission Denied Errors

```bash
# Run with sudo
sudo /per/etc/nixos/tools/scripts/wsl-backup-hpprobook.sh backup

# Check backup directory permissions
ls -la /var/log/backup

# Create log directory if missing
sudo mkdir -p /var/log/backup
sudo chmod 755 /var/log/backup
```

### WSL Export Fails

**Common Causes:**
- Insufficient disk space
- WSL still running
- File system corruption
- Antivirus interference

**Solutions:**

```powershell
# Check disk space
Get-PSDrive D | Select-Object Used, Free

# Force WSL shutdown
wsl --shutdown
Start-Sleep -Seconds 5

# Verify WSL stopped
wsl --list --running

# Disable antivirus temporarily
# (Windows Security -> Virus & threat protection -> Manage settings)

# Try export again
wsl --export NixOS D:\Backups\test-export.tar

# Check for file system errors
wsl --export NixOS \\?\D:\Backups\test-export.tar
```

### Rsync Errors

```bash
# Check rsync version
rsync --version

# Test backup location accessibility
ls -la $(wslpath 'D:/Backups/WSL-NixOS')

# Verify path conversion
wslpath 'D:/Backups/WSL-NixOS'
wslpath -w '/mnt/d/Backups/WSL-NixOS'

# Test rsync with verbose output
rsync -aAXvv --dry-run /per/etc/nixos/ /tmp/test/

# Check for permission issues
sudo rsync -aAXv /per/etc/nixos/ /mnt/d/Backups/test/
```

### Backup Verification Fails

```bash
# Check manifest file
cat /mnt/d/Backups/WSL-NixOS/incremental/20250124/.manifest.json | jq

# Manually count files
find /mnt/d/Backups/WSL-NixOS/incremental/20250124 -type f | wc -l

# Regenerate checksums
cd /mnt/d/Backups/WSL-NixOS/incremental/20250124
find . -type f ! -name '.checksum' ! -name '.manifest.json' \
    -exec sha256sum {} \; > .checksum

# Verify specific file
sha256sum /path/to/file
grep $(basename /path/to/file) .checksum
```

### PowerShell Execution Policy Issues

**Symptom:** Script cannot be loaded, not digitally signed error

**Error Message:**
```
File \\wsl.localhost\NixOS\...\WSL-Backup-Orchestrator.ps1 cannot be loaded.
The file is not digitally signed. You cannot run this script on the current system.
```

**Solution:**

The script must be run with `-ExecutionPolicy Bypass` as shown in the Quick Start section. If running directly:

```powershell
# Always use -ExecutionPolicy Bypass when running the script
powershell -ExecutionPolicy Bypass -File "\\wsl.localhost\NixOS\per\etc\nixos\tools\scripts\WSL-Backup-Orchestrator.ps1"

# Or set execution policy for current session only
Set-ExecutionPolicy -ExecutionPolicy Bypass -Scope Process
.\WSL-Backup-Orchestrator.ps1

# Check current execution policy
Get-ExecutionPolicy -List
```

**For Task Scheduler:**

Ensure the task arguments include `-ExecutionPolicy Bypass` (already configured in setup steps above).

**Security Note:** Using `-ExecutionPolicy Bypass` is safe for this trusted script. Never use it for untrusted scripts.

### Task Scheduler Issues

```powershell
# Check task exists
schtasks /query /tn "WSL NixOS Backup"

# View task details
schtasks /query /tn "WSL NixOS Backup" /fo list /v

# Check last run result
Get-ScheduledTaskInfo -TaskName "WSL NixOS Backup"

# View task history in Event Viewer
Get-WinEvent -LogName Microsoft-Windows-TaskScheduler/Operational |
    Where-Object {$_.Message -like "*WSL NixOS Backup*"} |
    Select-Object -First 10 TimeCreated, Message

# Test task manually
schtasks /run /tn "WSL NixOS Backup"
```

## Best Practices

### Backup Strategy

**3-2-1 Rule:**
- **3** copies of data (original + 2 backups)
- **2** different media types (local SSD + cloud/network)
- **1** off-site backup (cloud storage, remote location)

**Recommended Schedule:**
- **Full Export**: Daily at 2:00 AM
- **Incremental**: Hourly (if critical work)
- **Verification**: After each backup
- **Test Restore**: Monthly

### Pre-Backup Checklist

```bash
# Clean up before backup
sudo nix-collect-garbage -d
sudo nix-store --optimise

# Remove old logs
sudo journalctl --vacuum-time=7d

# Clear cache directories
rm -rf ~/.cache/*
rm -rf ~/.local/share/Trash/*

# Verify critical services running
systemctl status
```

### Post-Restore Checklist

```bash
# Verify system integrity
sudo nixos-rebuild test --flake /per/etc/nixos

# Check services
systemctl list-units --failed

# Verify network connectivity
ping -c 3 google.com

# Test SSH keys
ssh-add -l

# Verify sops-nix secrets
sops /per/etc/nixos/secrets/secrets.yaml

# Check user permissions
ls -la ~
id

# Verify Nix store
nix-store --verify

# Test application functionality
# (custom tests for your applications)
```

## Additional Resources

- [Emergency Recovery Guide](Emergency-Recovery) - WSL-specific recovery procedures
- [Installation Guide](Installation) - Initial system setup
- [Secret Management](Secret-Management) - sops-nix backup considerations
- [NixOS Manual](https://nixos.org/manual/nixos/stable/) - Official documentation

## Emergency Contacts

For backup issues:
- NixOS Community: [Discourse](https://discourse.nixos.org/)
- WSL Issues: [GitHub](https://github.com/microsoft/WSL/issues)
- Configuration Issues: [Repository Issues](https://github.com/FelixSchausberger/nixos/issues)

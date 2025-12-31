# Installation Guide

Complete installation procedures for NixOS with this configuration.

## Prerequisites

- NixOS installer ISO or live USB
- Basic familiarity with command line
- SSH key for GitHub access (for cloning private repositories)

## Custom Installer ISO (ZFS-ready)

The repo can build a bespoke installer ISO that already contains this flake, ZFS tooling, and the `install-nixos-zfs` workflow. This is the fastest way to deploy new machines because everything is preconfigured for Disko and `/per` paths.

1. **Provide SSH keys (optional but recommended)**
   ```bash
   install -Dm600 <(cat ~/.ssh/id_ed25519.pub) hosts/installer/authorized_keys
   ```
   The file is gitignored; append multiple keys with `cat >> hosts/installer/authorized_keys`.
2. **Build the ISO**
   ```bash
   nix build .#installer-iso
   ```
   The image ends up in `result/iso/nixos-minimal-*.iso`.
3. **Write to USB / attach to hypervisor**
   ```bash
   sudo dd if=result/iso/*.iso of=/dev/sdX bs=4M status=progress conv=fsync
   ```
   Replace `/dev/sdX` with your removable device (or use `balu`, `gnome-disks`, etc.).
4. **Boot and install**
   - The live system symlinks the repo to `/per/etc/nixos`, so `install-nixos-zfs` is available immediately.
   - SSH is already enabled with the keys from step 1, making remote installs trivial.
   - Run `install-nixos-zfs` to launch the guided ZFS/Disko installer and follow the prompts to pick the target host/disk.

## Installation Methods

### Disko Automated Installation (Recommended)

Fastest and most reliable installation using declarative disk management.

**What is disko?** Disko manages disk partitioning, formatting, and mounting declaratively through Nix configuration. This ensures reproducible, documented disk layouts.

#### Install NixOS with Disko

Boot from NixOS installer ISO and run:

```bash
# Clone repository
git clone git@github.com:FelixSchausberger/nixos.git
cd nixos

# Identify target disk
lsblk
ls -l /dev/disk/by-id/

# Install NixOS with automated partitioning
# Replace 'desktop' with your host (desktop, surface, portable)
# Replace /dev/nvme0n1 with your target disk
sudo nix run 'github:nix-community/disko#disko-install' -- \
  --flake '.#desktop' \
  --disk main /dev/nvme0n1

# System is now installed and bootable
```

**What this does:**
1. Partitions disk according to `hosts/<hostname>/disko.nix`
2. Formats filesystems (ext4 or ZFS depending on host)
3. Mounts everything at correct locations
4. Installs NixOS from flake configuration
5. Installs and configures bootloader

**Customization:**
- Edit `hosts/<hostname>/disko.nix` before installation to adjust partition sizes
- See "Disko Configuration Guide" section below for customization details
- Disko configs include swap partition configurations (adjust size as needed)

### Manual Installation

For users who prefer manual partitioning or need custom layouts not covered by disko.

#### Standard NixOS Installation

Follow the [official NixOS installation guide](https://nixos.org/manual/nixos/stable/#sec-installation):

1. **Partition disk** using `fdisk`, `parted`, or `gparted`
2. **Format filesystems**
3. **Mount at /mnt**
4. **Generate configuration**: `nixos-generate-config --root /mnt`
5. **Clone repository**: Clone this repo to `/mnt/per/etc/nixos`
6. **Install**: `nixos-install --flake /mnt/per/etc/nixos#hostname`

#### ZFS with Impermanence (Portable Host)

The portable host uses ZFS with ephemeral root. Reference guides:

**Official documentation:**
- [OpenZFS: NixOS Root on ZFS](https://openzfs.github.io/openzfs-docs/Getting%20Started/NixOS/index.html)
- [NixOS installation with opt-in state](https://gist.github.com/Quelklef/e5d0d9ea0c2777db45f0779b9996c94b)

**Using disko (recommended):**
The `hosts/portable/disko.nix` configuration automates ZFS setup with impermanence:

```bash
# Install portable host with ZFS
sudo nix run 'github:nix-community/disko#disko-install' -- \
  --flake '.#portable' \
  --disk main /dev/nvme0n1
```

**ZFS dataset layout:**
```
rpool/eyd/
├── root (ephemeral, rolled back to @blank on boot)
├── nix (persistent, no snapshots)
├── per (persistent, snapshots enabled)
└── home (persistent, snapshots enabled)
```

The `hosts/boot-zfs.nix` module handles automatic root rollback via initrd service.

## Post-Installation Configuration

### If Using Disko (Automated Installation)

Disko-install handles most configuration automatically. Only required steps:

1. **Set user password**

```bash
# After first boot, login and set password
passwd schausberger
```

2. **Configure secrets** (see Secret Management section below)

3. **Customize configuration** as needed

### If Using Manual Installation

For manual installations, additional configuration required:

1. **Clone repository** (if not done during install)

```bash
sudo mkdir -p /per/etc/nixos
sudo chown schausberger:users /per/etc/nixos
git clone git@github.com:FelixSchausberger/nixos.git /per/etc/nixos
cd /per/etc/nixos
```

2. **Create host configuration**

Use existing hosts as templates (`hosts/desktop/`, `hosts/surface/`, etc.):

```bash
# Generate hardware configuration
sudo nixos-generate-config --show-hardware-config > /tmp/hardware-configuration.nix

# Create host directory
mkdir -p hosts/newhostname

# Move hardware configuration
mv /tmp/hardware-configuration.nix hosts/newhostname/

# Create host configuration (use existing host as template)
cp hosts/desktop/default.nix hosts/newhostname/

# Create home profile (use existing profile as template)
cp -r home/profiles/desktop home/profiles/newhostname
```

3. **Create disko configuration** (optional but recommended)

```bash
# Use existing disko config as template
cp hosts/desktop/disko.nix hosts/newhostname/

# Edit to match your partition layout
# See "Disko Configuration Guide" section below for details
```

### Configure Secret Management

Set up sops-nix for encrypted secrets.

#### Generate SSH Key

```bash
# Generate SSH key pair
ssh-keygen -t ed25519 -C "email@example.com"

# Convert public key to age format
ssh-to-age -i ~/.ssh/id_ed25519.pub
# Output: age1... (copy this)
```

#### Configure sops

```bash
# Add age public key to .sops.yaml
# Edit .sops.yaml and add your age key to the keys list

# Create age key file for system
sudo mkdir -p /per/system
sudo ssh-to-age -i ~/.ssh/id_ed25519 > /per/system/sops-key.txt
sudo chmod 600 /per/system/sops-key.txt
```

#### Initialize Secrets

```bash
# Set age key environment variable
export SOPS_AGE_KEY=$(cat ~/.ssh/id_ed25519 | ssh-to-age)

# Create secrets file if it doesn't exist
touch secrets/secrets.yaml

# Edit secrets
sops secrets/secrets.yaml
```

Add required secrets for your host. See [Secret Management](Secret-Management) wiki page for details.

### Build System Configuration

```bash
# Test configuration without making permanent changes
sudo nixos-rebuild test --flake .#newhostname

# If successful, activate permanently
sudo nixos-rebuild switch --flake .#newhostname

# Or using nh (recommended after initial install)
nh os switch
```

### Verify Installation

```bash
# Check system status
systemctl status

# Verify ZFS pools (if using ZFS)
zpool status
zfs list

# Test emergency recovery
emergency-status

# Verify secrets are accessible
ls -l /run/secrets/
```

## VM Testing

Test configurations in virtual machines before physical deployment.

```bash
# Build VM for specific host
nix run .#vm-desktop
nix run .#vm-portable
nix run .#vm-surface
nix run .#vm-hp-probook-wsl

# VM will boot in QEMU window
# Test configuration changes safely
```

## Troubleshooting

### Boot Issues

If system fails to boot:

1. Boot with kernel parameter: `systemd.unit=rescue.target`
2. Check bootloader configuration in `hosts/hostname/boot-zfs.nix`
3. Verify ZFS pool imports correctly: `zpool import -f`
4. Check emergency recovery: [Emergency Recovery](Emergency-Recovery)

### Hardware Configuration

If hardware not detected:

```bash
# Regenerate hardware configuration
sudo nixos-generate-config --show-hardware-config

# Compare with existing configuration
# Add missing hardware modules
```

### Secret Access

If secrets fail to decrypt:

1. Verify sops-key.txt exists: `/per/system/sops-key.txt`
2. Check .sops.yaml has correct age keys
3. Re-encrypt secrets: `sops updatekeys secrets/secrets.yaml`
4. See [Secret Management](Secret-Management) for details

## Next Steps

After successful installation:

1. Configure user environment in home profile
2. Add host-specific secrets
3. Set up development environment: `nix develop`
4. Enable desired modules in host configuration
5. Review [Contributing](Contributing) for development workflow

## Disko Configuration Guide

The repository includes disko configurations for declarative disk management.

### What is disko?

Disko enables you to declare your disk layout (partitions, filesystems, mount points) in Nix configuration. This makes installations:

- **Reproducible**: Same disk layout every time
- **Documented**: Partition scheme is self-documenting
- **Automated**: No manual partitioning steps
- **Version controlled**: Changes tracked in git

### Available Configurations

- `hosts/desktop/disko.nix`: Standard desktop with ext4, 16GB swap
- `hosts/surface/disko.nix`: Surface laptop with ext4, 8GB swap
- `hosts/portable/disko.nix`: ZFS with impermanence, optional swap
- `hosts/hp-probook-wsl/`: No disko config (WSL manages its own storage)

### Customizing Partition Layout

#### Changing Disk Device

Before installation, update the device path in the disko config:

```nix
# hosts/desktop/disko.nix
disk = {
  main = {
    device = "/dev/disk/by-id/nvme-Samsung_SSD_970_EVO_Plus_1TB_S4J4NF0N123456";
    # or
    device = "/dev/nvme0n1";
```

#### Adjusting Swap Size

Edit the swap partition size in the config:

```nix
swap = {
  size = "32G";  # Change from 16G to 32G
  content = {
    type = "swap";
    randomEncryption = true;
  };
};
```

#### Adding/Removing Swap

**Remove swap entirely:**

```nix
# Simply delete or comment out the swap partition block
# swap = { ... };
```

**Add swap to portable (ZFS) host:**

Uncomment the swap section in `hosts/portable/disko.nix`:

```nix
swap = {
  priority = 2;
  size = "16G";
  content = {
    type = "swap";
    randomEncryption = true;
  };
};
```

### Reinstalling with Different Partitions

If you want to change partition layout on an existing system:

1. **Backup all data** (this is destructive)
2. Update disko config with desired layout
3. Boot NixOS installer ISO
4. Run disko-install with new config
5. Restore persistent data from backup

Example: Adding swap to desktop

```bash
# 1. Backup /per and /home
rsync -av /per /backup/
rsync -av /home /backup/

# 2. Edit hosts/desktop/disko.nix to increase swap from 16G to 32G

# 3. Boot installer ISO

# 4. Reinstall with new partition layout
sudo nix run 'github:nix-community/disko#disko-install' -- \
  --flake '.#desktop' \
  --disk main /dev/nvme0n1

# 5. Restore data
rsync -av /backup/per/ /per/
rsync -av /backup/home/ /home/
```

### ZFS-Specific Notes (Portable Host)

The portable host uses ZFS with impermanence:

- **Ephemeral root**: Root filesystem rolled back to blank snapshot on boot
- **Persistent datasets**: `/per`, `/home`, `/nix` survive reboots
- **Snapshots**: Automatic snapshots enabled for `/per` and `/home`
- **Blank snapshot**: Created by `postCreateHook` in disko config

The `boot-zfs.nix` module handles the root rollback via initrd service.

### Testing in VMs

Test disko configs safely in VMs before physical installation:

```bash
# Build VM with disko configuration
nix run .#vm-desktop

# VM creates temporary disk image
# No risk to physical hardware
```

### Troubleshooting

#### Device not found

If `/dev/disk/by-id/changeme` doesn't exist:

```bash
# List available disks
ls -l /dev/disk/by-id/

# Update disko config with actual device ID
```

#### Partition table in use

If disk has existing partitions:

```bash
# Wipe existing partition table (DESTRUCTIVE)
sudo wipefs -a /dev/nvme0n1
sudo sgdisk --zap-all /dev/nvme0n1

# Retry disko-install
```

#### ZFS pool import failure

If ZFS pool won't import:

```bash
# Force import
sudo zpool import -f rpool

# Check pool status
sudo zpool status
```

## Additional Resources

- [Main README](../../) - Quick reference
- [Secret Management](Secret-Management) - Detailed sops-nix guide
- [Emergency Recovery](Emergency-Recovery) - Troubleshooting procedures
- [NixOS Manual](https://nixos.org/manual/nixos/stable/) - Official documentation
- [Disko Documentation](https://github.com/nix-community/disko) - Upstream disko docs

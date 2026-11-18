# FelixSchausberger/nixos Wiki

Welcome to the documentation wiki for this NixOS and Home Manager configuration.

## Quick Navigation

### Getting Started
- **[Installation](Installation)** - Complete installation guide for VMDK images and ZFS
- **[Secret Management](Secret-Management)** - sops-nix setup and usage

### Operations
- **[Emergency Recovery](Emergency-Recovery)** - System recovery procedures and troubleshooting
- **[Manual Follow-Ups](Manual-Follow-Ups)** - Device-side settings and recurring repairs the flake cannot manage
- **[Intel AMT Remote Management](Intel-AMT-Remote-Management)** - Out-of-band access, power control, and S5 resurrection of the m920q
- **[Test Coverage Research](Test-Coverage-Research)** - State of the art and future directions for NixOS configuration testing coverage

## Repository Overview

This is a personal NixOS and Home Manager configuration using:
- Flakes and flake-parts architecture
- Modular system and home configurations
- Multiple host support (desktop, m920q, surface, hp-probook-wsl)
- ZFS with opt-in state (darling erasure)
- sops-nix for secret management

### Main Repository

- [README.md](https://github.com/FelixSchausberger/nixos/blob/main/README.md) - Technical reference and quick start
- [AGENTS.md](https://github.com/FelixSchausberger/nixos/blob/main/AGENTS.md) - AI assistant guidelines
- [GitHub Repository](https://github.com/FelixSchausberger/nixos)

### Key Features

**System Management:**
- Automated CI/CD pipeline with security scanning
- Snapshot testing using namaka
- Pre-commit hooks with prek
- Personal binary cache (felixschausberger.cachix.org)

**Architecture:**
- Modular system configurations in `modules/system/`
- Modular home configurations in `modules/home/`
- Custom packages in `pkgs/`
- Development tools and templates in `tools/`

**Host Configurations:**
- Desktop workstation (desktop)
- Homelab server (m920q)
- Microsoft Surface (surface)
- WSL environment (hp-probook-wsl)
- Portable recovery ISO (portable, `.#installer-iso-portable`)
- Shelf config (hp-probook-vmware, `flake.legacyConfigurations`)

## Documentation Structure

The wiki only contains operational runbooks that are hard to keep inline:

- **Installation** for machine setup and provisioning
- **Emergency Recovery** for lockout and repair workflows
- **Manual Follow-Ups** for device-side settings and repairs that recur
- **Secret Management** for sops-nix key and secret operations
- **Intel AMT Remote Management** for out-of-band access and power control

For quick reference and architecture overview, see the
[main README](https://github.com/FelixSchausberger/nixos/blob/main/README.md).

## Getting Help

- Check relevant wiki pages for detailed procedures
- Review [Emergency Recovery](Emergency-Recovery) for troubleshooting
- Open issues on [GitHub](https://github.com/FelixSchausberger/nixos/issues)

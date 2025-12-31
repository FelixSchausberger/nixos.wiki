# FelixSchausberger/nixos Wiki

Welcome to the documentation wiki for this NixOS and Home Manager configuration.

## Quick Navigation

### Getting Started
- **[Installation](Installation)** - Complete installation guide for VMDK images and ZFS
- **[Secret Management](Secret-Management)** - sops-nix setup and usage

### Operations
- **[Emergency Recovery](Emergency-Recovery)** - System recovery procedures and troubleshooting
- **[Cachix Setup](Cachix-Setup)** - Binary cache configuration for faster builds
- **[Backup and Recovery](Backup-and-Recovery)** - Backup strategies and recovery procedures

### Development
- **[Contributing](Contributing)** - Development guidelines and workflow
- **[GitHub Repository Setup](GitHub-Repository-Setup)** - Required settings for CI/CD and automation

## Repository Overview

This is a personal NixOS and Home Manager configuration using:
- Flakes and flake-parts architecture
- Modular system and home configurations
- Multiple host support (desktop, portable, surface, hp-probook-wsl)
- ZFS with opt-in state (darling erasure)
- sops-nix for secret management

### Main Repository

- [README.md](../../) - Technical reference and quick start
- [CLAUDE.md](../../blob/main/CLAUDE.md) - AI assistant guidelines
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
- Portable laptop (portable)
- Microsoft Surface (surface)
- WSL environment (hp-probook-wsl)

## Documentation Structure

The wiki provides detailed documentation that supplements the main README:

- **Installation guides** cover complete setup procedures
- **Operational guides** explain system management and recovery
- **Development guides** define contribution workflows and standards

For quick reference and architecture overview, see the [main README](../../).

## Getting Help

- Check relevant wiki pages for detailed procedures
- Review [Emergency Recovery](Emergency-Recovery) for troubleshooting
- See [Contributing](Contributing) for development questions
- Open issues on [GitHub](https://github.com/FelixSchausberger/nixos/issues)


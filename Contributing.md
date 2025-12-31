# Contributing

Development guidelines and contribution workflow for this NixOS configuration.

## Getting Started

### Prerequisites

- NixOS or Nix installed
- Git configured with SSH access to GitHub
- Basic understanding of Nix language
- Familiarity with flakes

### Development Environment

```bash
# Clone repository
git clone git@github.com:FelixSchausberger/nixos.git
cd nixos

# Enter development shell
nix develop

# Development shell includes:
# - alejandra (formatter)
# - commitizen (commit message validation)
# - git
# - prek (pre-commit hooks)
# - namaka (snapshot testing)
```

## Contribution Workflow

### 1. Create Feature Branch

Follow branch naming conventions:

```bash
# Feature branches
git checkout -b feature/add-hyprland-config
git checkout -b feature/improve-zfs-setup

# Bug fix branches
git checkout -b fix/zellij-startup-error
git checkout -b fix/fish-shell-loop

# Maintenance branches
git checkout -b chore/update-dependencies
git checkout -b chore/refactor-modules

# Documentation branches
git checkout -b docs/improve-installation-guide
git checkout -b docs/add-cachix-setup

# Test branches
git checkout -b test/add-module-tests
git checkout -b test/improve-ci-coverage
```

### 2. Make Changes

**Best practices:**
- Make one logical change per commit
- Test changes locally before committing
- Update documentation when changing behavior
- Add tests for new functionality
- Follow existing code style

**Testing changes:**

```bash
# Validate flake syntax
nix flake check

# Test configuration build
sudo nixos-rebuild build --flake .

# Test temporarily (no permanent changes)
sudo nixos-rebuild test --flake .

# Run snapshot tests
namaka check

# Run all pre-commit hooks
prek run --all-files
```

### 3. Commit Changes

Follow Conventional Commits specification:

```bash
# Stage changes
git add -A

# Commit with conventional format
git commit -m "feat: add Hyprland window manager configuration"
git commit -m "fix: resolve fish shell startup loop"
git commit -m "chore: update flake inputs"
git commit -m "docs: improve installation guide"
git commit -m "test: add ZFS module tests"
```

**Commit message format:**

```
<type>: <subject>

<optional body>

<optional footer>
```

**Types:**
- `feat:` - New feature
- `fix:` - Bug fix
- `chore:` - Maintenance tasks
- `docs:` - Documentation changes
- `refactor:` - Code restructuring without behavior changes
- `test:` - Test additions or modifications
- `ci:` - CI/CD configuration changes

**Subject line rules:**
- Use imperative mood ("add" not "added" or "adds")
- Don't capitalize first letter
- No period at the end
- Maximum 72 characters

**Examples:**

```bash
git commit -m "feat: add ZFS encryption support

Implements encryption for ZFS pools with key management
through sops-nix. Includes automated key rotation and
recovery procedures.

Closes #42"

git commit -m "fix: resolve fish shell startup loop

Fish shell was exec'ing Zellij which was exec'ing fish,
creating infinite loop. Fixed by adding loop detection
and emergency mode bypass.

Fixes #38"
```

### 4. Push and Create Pull Request

```bash
# Push branch
git push -u origin feature/branch-name

# Create pull request
gh pr create --title "Add feature name" --body "Description of changes

## Changes
- Item 1
- Item 2

## Testing
- Tested locally
- CI passes
- No breaking changes
"
```

**Pull request guidelines:**
- Clear, descriptive title
- Explain what and why, not how
- Reference related issues
- Include testing evidence
- Note breaking changes

### 5. Code Review

**As author:**
- Respond to feedback promptly
- Make requested changes in new commits
- Mark conversations as resolved
- Don't force-push during review

**As reviewer:**
- Be constructive and specific
- Explain reasoning for suggestions
- Approve when satisfied
- Request changes if needed

### 6. Merge

**Merge requirements:**
- All CI checks pass
- At least one approval (for significant changes)
- No unresolved conversations
- Commits follow conventions

**Merge process:**
- Squash and merge (default)
- Ensure commit message follows conventions
- Delete branch after merge

## Code Quality Standards

### Nix Code Style

**Formatting:**
- Use alejandra formatter
- Run automatically via prek hooks
- Consistent indentation (2 spaces)

```bash
# Format all Nix files
nix fmt

# Or use alejandra directly
alejandra .
```

**Code organization:**

```nix
{
  config,
  lib,
  pkgs,
  ...
}: {
  # Imports first
  imports = [
    ./module1.nix
    ./module2.nix
  ];

  # Options
  options = {
    # Define module options
  };

  # Configuration
  config = {
    # Module implementation
  };
}
```

**Naming conventions:**
- Use camelCase for option names
- Use kebab-case for file names
- Use descriptive names (no abbreviations)

### Module Design

**Good module characteristics:**
- Single responsibility
- Clear options interface
- Comprehensive documentation
- Sensible defaults
- Composable with other modules

**Module template:**

```nix
{
  config,
  lib,
  pkgs,
  ...
}:
with lib; {
  options.programs.mymodule = {
    enable = mkEnableOption "mymodule";

    package = mkOption {
      type = types.package;
      default = pkgs.mymodule;
      description = "Package to use for mymodule";
    };

    settings = mkOption {
      type = types.attrs;
      default = {};
      description = "Configuration for mymodule";
    };
  };

  config = mkIf config.programs.mymodule.enable {
    home.packages = [config.programs.mymodule.package];

    xdg.configFile."mymodule/config.toml".source =
      (pkgs.formats.toml {}).generate "mymodule-config"
        config.programs.mymodule.settings;
  };
}
```

### Documentation Standards

**Inline documentation:**

```nix
# High-level explanation of what this does
{
  # Option documentation
  option = mkOption {
    type = types.str;
    description = "Clear description of what this option controls";
    example = "example value";
  };

  # Complex logic explanation
  # This calculates X by doing Y because Z
  config.setting = complexFunction input;
}
```

**Documentation principles:**
- Describe current state, not changes
- Be concise but complete
- Use technical language (no business talk)
- Include examples where helpful
- No emojis in documentation

### Testing Requirements

**What to test:**
- New modules and packages
- Configuration changes
- Complex logic
- Integration between components

**Test types:**

1. **Snapshot tests** (namaka):
```nix
# tests/modules/mymodule/expr.nix
{ pkgs }:
{
  inherit (pkgs) mymodule;
  output = pkgs.mymodule.someAttribute;
}
```

2. **Build tests**:
```bash
# Test package builds
nix build .#mypackage

# Test host configuration builds
nix build .#nixosConfigurations.desktop.config.system.build.toplevel
```

3. **VM tests**:
```bash
# Test in virtual machine
nix run .#vm-desktop
```

## CI/CD Pipeline

### Pipeline Stages

1. **Security:**
   - Trivy vulnerability scanning
   - Secret detection (TruffleHog)
   - Runs on all PRs and pushes

2. **CI Check:**
   - Flake validation
   - Build representative configuration
   - Build custom packages
   - Run snapshot tests (namaka)

3. **Deployment Ready:**
   - Generate deployment report
   - Only on main branch
   - Indicates ready for production

### Local CI Testing

```bash
# Test full PR workflow with act
act pull_request

# Dry run specific job
act pull_request --job security --dryrun

# Run CI checks only
act pull_request --job ci-check
```

### Cachix Integration

**Pull requests:**
- Pull from cache
- Do not push to cache

**Main branch:**
- Pull from cache
- Push successful builds

See [Cachix Setup](Cachix-Setup) for details.

## Pre-commit Hooks

Hooks run automatically before commit:

**Enabled hooks:**
- `alejandra` - Nix formatter
- `deadnix` - Dead code detection
- `statix` - Nix linting
- `flake-checker` - Flake validation
- `prettier` - Markdown/JSON/YAML formatting
- `ripsecrets` - Secret detection
- `yamlfmt` - YAML formatting
- `taplo` - TOML formatting
- `commitizen-check` - Commit message validation
- `namaka-check` - Snapshot tests
- `pre-commit-hook-ensure-sops` - Secrets encryption

**Manual execution:**

```bash
# Install hooks (done automatically in dev shell)
prek install

# Run all hooks
prek run --all-files

# Run on staged files only
prek run
```

## Common Development Tasks

### Adding a New Package

1. Create package directory:
```bash
mkdir -p pkgs/mypackage
```

2. Create package definition:
```nix
# pkgs/mypackage/default.nix
{
  rustPlatform,
  fetchFromGitHub,
  lib,
  ...
}:
rustPlatform.buildRustPackage rec {
  pname = "mypackage";
  version = "1.0.0";
  # ... package definition
}
```

3. Add to flake.nix:
```nix
packages = {
  mypackage = pkgs.callPackage ./pkgs/mypackage {};
};
```

4. Add tests:
```nix
# tests/packages/mypackage/expr.nix
{ pkgs }:
{
  inherit (pkgs) mypackage;
}
```

5. Build and test:
```bash
nix build .#mypackage
namaka check
```

See [tools/templates/CLAUDE.md](../tools/templates/CLAUDE.md) for package design principles.

### Adding a New Module

1. Create module file:
```bash
# System module
mkdir -p modules/system/mymodule
touch modules/system/mymodule/default.nix

# Home module
mkdir -p modules/home/tui/mymodule
touch modules/home/tui/mymodule/default.nix
```

2. Implement module (see template above)

3. Import in host configuration:
```nix
imports = [
  ./mymodule
];
```

4. Test module:
```bash
nix build .#nixosConfigurations.desktop.config.system.build.toplevel
```

### Adding a New Host

1. Create host directory:
```bash
mkdir -p hosts/newhostname
mkdir -p home/profiles/newhostname
```

2. Create required files:
```bash
# hosts/newhostname/
# - default.nix (host configuration)
# - hardware-configuration.nix (generated)
# - boot-zfs.nix (bootloader config)

# home/profiles/newhostname/
# - default.nix (home configuration)
```

3. Add to flake.nix hosts output

4. Build and test:
```bash
nix build .#nixosConfigurations.newhostname.config.system.build.toplevel
```

### Updating Dependencies

```bash
# Update all inputs
nix flake update

# Update specific input
nix flake lock --update-input nixpkgs

# Test after update
nix flake check
sudo nixos-rebuild test --flake .

# Commit lockfile
git add flake.lock
git commit -m "chore: update flake inputs"
```

## Debugging

### Flake Evaluation Errors

```bash
# Show detailed trace
nix flake check --show-trace

# Evaluate specific attribute
nix eval .#nixosConfigurations.desktop.config.system.build.toplevel --show-trace

# Use nix repl for interactive debugging
nix repl
> :lf .
> nixosConfigurations.desktop.config.programs
```

### Build Errors

```bash
# Show build logs
nix build .#package --print-build-logs

# Keep build directory for inspection
nix build .#package --keep-failed

# Use different log format
nix build .#package --log-format internal-json
```

### Module Issues

```bash
# Evaluate module options
nix eval .#nixosConfigurations.desktop.options.programs.mymodule

# Check module documentation
nixos-option programs.mymodule

# Verify module is loaded
nix eval .#nixosConfigurations.desktop.config.programs.mymodule.enable
```

## Communication

### Asking for Help

**Good questions include:**
- What you're trying to accomplish
- What you've tried
- Relevant error messages
- Minimal reproduction steps

**Channels:**
- GitHub Issues - Bugs and feature requests
- GitHub Discussions - General questions
- Pull Request comments - Code-specific questions

### Reporting Bugs

**Include:**
- Clear description of issue
- Steps to reproduce
- Expected vs actual behavior
- System information (nixos-version, flake.lock)
- Relevant logs or error messages

**Template:**

```markdown
## Description
Brief description of the bug

## Steps to Reproduce
1. Step one
2. Step two
3. Step three

## Expected Behavior
What should happen

## Actual Behavior
What actually happens

## Environment
- NixOS version: `nixos-version --json`
- Flake inputs: relevant portions of flake.lock
- Host configuration: desktop/portable/etc

## Logs
```
relevant logs
```

## Additional Resources

- [Main README](../../) - Quick reference
- [Installation Guide](Installation) - Setup procedures
- [Cachix Setup](Cachix-Setup) - Binary cache
- [Emergency Recovery](Emergency-Recovery) - Troubleshooting
- [CLAUDE.md](../../blob/main/CLAUDE.md) - AI assistant guidelines
- [tools/templates/CLAUDE.md](../tools/templates/CLAUDE.md) - Package design principles
- [NixOS Manual](https://nixos.org/manual/nixos/stable/)
- [Nix Language](https://nixos.org/manual/nix/stable/language/)
- [Home Manager Manual](https://nix-community.github.io/home-manager/)

## Recognition

Contributors are recognized in:
- Git commit history
- GitHub contributors page
- Release notes (for significant contributions)

Thank you for contributing to this configuration!

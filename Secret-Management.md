# Secret Management

Comprehensive guide to managing secrets with sops-nix and age encryption.

## Architecture

This configuration uses sops-nix for secret management with the following design:

**Single Shared Secrets File:**
- All secrets stored in `secrets/secrets.yaml`
- Encrypted using age encryption
- Supports multiple recipients (different hosts/users)
- Version controlled (encrypted content only)

**Encryption Keys:**
- Age keys are derived from SSH keys
- Each host decrypts with its own SSH host key at
  `/per/etc/ssh/ssh_host_ed25519_key` (`sops.age.sshKeyPaths` in
  `modules/system/sops-common.nix`)
- User secrets are encrypted to the user's age recipient and decrypted by the
  Home Manager sops module
- There is no `sops.age.keyFile` and no `/per/system/sops-key.txt`

## Initial Setup

### Generate SSH Key

```bash
# Generate ED25519 SSH key pair
ssh-keygen -t ed25519 -C "your_email@example.com"

# Key will be saved to:
# Private: ~/.ssh/id_ed25519
# Public:  ~/.ssh/id_ed25519.pub
```

### Convert to Age Format

```bash
# Convert SSH public key to age format
ssh-to-age -i ~/.ssh/id_ed25519.pub

# Output format: age1... (save this)
# This is your age public key
```

### Register the Host Recipient

Host keys are generated and registered from a dev machine:

```bash
nix run .#new-host-keys generate <hostname>
# or, for an already installed host:
nix run .#new-host-keys backup <hostname> root@<target-ip>
```

The command writes the age recipient into `.sops.yaml`, rekeys
`secrets/secrets.yaml`, and stores the private key as the Bitwarden vault item
`host/<hostname>`. `nix run .#install-remote` plants it at
`/per/etc/ssh/ssh_host_ed25519_key` during installation.

The first run needs the Bitwarden CLI pointed at the fleet Vaultwarden:

```bash
nix shell nixpkgs#bitwarden-cli -c bw config server https://m920q.tailf2f0ca.ts.net:8447
```

### Configure .sops.yaml

Add the user's age public key; host recipients are added by `new-host-keys`:

```yaml
keys:
  - &user_key age1... # Your age public key from ssh-to-age
  - &host_key age1... # Added by nix run .#new-host-keys

creation_rules:
  - path_regex: secrets/secrets.yaml$
    key_groups:
      - age:
          - *user_key
          - *host_key
```

### Initialize Secrets File

```bash
# Set age key environment variable
export SOPS_AGE_KEY=$(ssh-to-age -private-key -i ~/.ssh/id_ed25519)

# Create secrets file
touch secrets/secrets.yaml

# Edit with sops
sops secrets/secrets.yaml
```

## Working with Secrets

### Adding Secrets

Edit the secrets file:

```bash
# Set age key (if not already set)
export SOPS_AGE_KEY=$(ssh-to-age -private-key -i ~/.ssh/id_ed25519)

# Edit secrets
sops secrets/secrets.yaml
```

Add secrets in YAML format:

```yaml
github:
  token: ghp_...

claude:
  api_key: sk-ant-...

wifi:
  home:
    ssid: "MyNetwork"
    password: "MyPassword"

ssh:
  private_key: |
    -----BEGIN OPENSSH PRIVATE KEY-----
    ...
    -----END OPENSSH PRIVATE KEY-----
```

Save and exit. sops automatically encrypts the file.

### Using Secrets in Configuration

Declare secrets in host configuration:

```nix
# In hosts/hostname/default.nix
{
  sops.secrets = {
    "github/token" = {
      owner = "username";
      group = "users";
      mode = "0400";
    };

    "wifi/home/password" = {
      owner = "root";
      group = "networkmanager";
      mode = "0440";
    };
  };
}
```

Reference secrets in configuration:

```nix
# Access secret path
config.sops.secrets."github/token".path
# Results in: /run/secrets/github/token

# Example usage
programs.git.extraConfig = {
  github.token = config.sops.secrets."github/token".path;
};
```

### Editing Existing Secrets

```bash
# Edit secrets file
sops edit secrets/secrets.yaml

# sops automatically:
# 1. Decrypts file for editing
# 2. Opens in $EDITOR
# 3. Re-encrypts on save
```

## Managing Recipients

### Adding New Recipients

For a host, run `nix run .#new-host-keys generate <hostname>` (or `backup` for
an installed host), which edits `.sops.yaml` and rekeys in one step.

For a user, convert the public key and add it by hand:

```bash
# Convert public key to age format
ssh-to-age -i ~/.ssh/id_ed25519.pub
# Output: age1new... (copy this)

# Add to .sops.yaml, then re-encrypt for all recipients
sops updatekeys secrets/secrets.yaml
```

Updated `.sops.yaml`:

```yaml
keys:
  - &user_key age1...
  - &host_key age1new...

creation_rules:
  - path_regex: secrets/secrets.yaml$
    key_groups:
      - age:
          - *user_key
          - *host_key
```

### Removing Recipients

```bash
# Remove age key from .sops.yaml
# Edit .sops.yaml and remove the key

# Re-encrypt without removed recipient
sops updatekeys secrets/secrets.yaml

# Removed recipient can no longer decrypt secrets
```

## Key Rotation

Rotate encryption keys periodically for security.

### Rotate Age Keys

```bash
# Generate new SSH key
ssh-keygen -t ed25519 -C "new_key@example.com" -f ~/.ssh/id_ed25519_new

# Convert to age
ssh-to-age -i ~/.ssh/id_ed25519_new.pub
# Output: age1rotated...

# Add new key to .sops.yaml
# Keep old key temporarily

# Re-encrypt with both keys
sops updatekeys secrets/secrets.yaml

# Test with new key
export SOPS_AGE_KEY=$(ssh-to-age -private-key -i ~/.ssh/id_ed25519_new)
sops secrets/secrets.yaml

# If successful, remove old key from .sops.yaml
# Re-encrypt without old key
sops updatekeys secrets/secrets.yaml
```

### Rotate a Host Key

Re-fetch the live host key, replace the vault item, and rekey:

```bash
nix run .#new-host-keys backup <hostname> root@<target-ip> --replace
sops updatekeys secrets/secrets.yaml
```

`new-host-keys` rewrites the host recipient in `.sops.yaml`; the old key stops
decrypting after the rekey.

## Troubleshooting

### Cannot Decrypt Secrets

**Symptom:** `sops edit` fails with decryption error

**Solutions:**

1. Verify age key environment variable:
```bash
echo $SOPS_AGE_KEY
# Should output: AGE-SECRET-KEY-1...
```

2. Check .sops.yaml configuration:
```bash
# Verify your age public key is listed
cat .sops.yaml
```

3. Verify the host recipient:
```bash
# The host's age recipient, derived from its SSH host key
ssh-to-age -i /per/etc/ssh/ssh_host_ed25519_key.pub
# Compare it with the host_key entry in .sops.yaml
cat .sops.yaml
```

4. Re-export age key:
```bash
export SOPS_AGE_KEY=$(ssh-to-age -private-key -i ~/.ssh/id_ed25519)
```

### Secrets Not Available at Runtime

**Symptom:** `/run/secrets/name` doesn't exist or has wrong permissions

**Solutions:**

1. Verify secret declaration:
```nix
sops.secrets."path/to/secret" = {
  # Check owner/group/mode
};
```

2. Check sops-nix activation:
```bash
systemctl status sops-nix
journalctl -u sops-nix
```

3. Verify the host key path:
```nix
# Shared configuration (modules/system/sops-common.nix)
sops.age.sshKeyPaths = ["/per/etc/ssh/ssh_host_ed25519_key"];
```

4. Rebuild system:
```bash
sudo nixos-rebuild switch --flake .
```

### Wrong Permissions

**Symptom:** Application cannot read secret file

**Solution:**

```nix
sops.secrets."path/to/secret" = {
  owner = "application_user";
  group = "application_group";
  mode = "0400";  # Or 0440 for group read
};
```

### Secret Format Issues

**Symptom:** sops edit shows malformed YAML

**Solutions:**

1. Validate YAML syntax:
```bash
# Decrypt to file
sops -d secrets/secrets.yaml > /tmp/secrets.yaml

# Validate with yamllint
yamllint /tmp/secrets.yaml

# Fix issues and re-encrypt
sops -e /tmp/secrets.yaml > secrets/secrets.yaml
```

2. Check for special characters:
- Quote strings with special characters
- Use `|` for multiline strings
- Escape backslashes

## Security Best Practices

### Key Management

1. **Never commit private keys**
   - User SSH key stays in `~/.ssh/id_ed25519`
   - Host SSH key stays at `/per/etc/ssh/ssh_host_ed25519_key`
   - Bitwarden holds the host key backup as `host/<hostname>`

2. **Use separate keys per environment**
   - Development key for testing
   - Production key for live systems
   - Never share keys between environments

3. **Rotate keys regularly**
   - Rotate at least annually
   - Rotate immediately if compromised
   - Keep old keys temporarily for transition

### Secret Handling

1. **Minimal permissions**
   - Set owner to specific user
   - Use mode 0400 (read-only for owner)
   - Only 0440 if group access needed

2. **Audit secret usage**
   - Document which services use which secrets
   - Remove unused secrets
   - Review access permissions regularly

3. **Separate sensitive secrets**
   - Consider separate files for highly sensitive data
   - Use different encryption keys
   - Limit recipient access

### Backup and Recovery

1. **Backup encryption keys**
   - Store private keys securely offline
   - Document key recovery procedures
   - Test recovery process

2. **Backup secrets file**
   - Git provides version history
   - Keep secure offline backup
   - Encrypted backups only

3. **Document emergency access**
   - Multiple recipients for critical secrets
   - Recovery procedures documented
   - Emergency contact information

## Integration Examples

### GitHub Token

```nix
# Declare secret
sops.secrets."github/token" = {};

# Use in git configuration
programs.git.extraConfig = {
  github.token = config.sops.secrets."github/token".path;
};

# Use in nix configuration
nix.extraOptions = ''
  access-tokens = github.com=$(cat ${config.sops.secrets."github/token".path})
'';
```

### WiFi Password

```nix
# Declare secret
sops.secrets."wifi/home/password" = {
  owner = "root";
  group = "networkmanager";
  mode = "0440";
};

# Use in NetworkManager
networking.networkmanager.ensureProfiles.profiles = {
  "Home" = {
    connection.type = "wifi";
    wifi.ssid = "MyNetwork";
    wifi-security = {
      key-mgmt = "wpa-psk";
      psk = config.sops.secrets."wifi/home/password".path;
    };
  };
};
```

### SSH Private Key

```nix
# Declare secret
sops.secrets."ssh/private_key" = {
  owner = "username";
  mode = "0400";
};

# Create symbolic link
home.file.".ssh/id_ed25519" = {
  source = config.sops.secrets."ssh/private_key".path;
};
```

## Additional Resources

- [sops-nix Documentation](https://github.com/Mic92/sops-nix)
- [age Encryption](https://age-encryption.org/)
- [SOPS Documentation](https://github.com/mozilla/sops)
- [Installation Guide](Installation) - Initial setup
- [Contributing](Contributing) - Development workflow

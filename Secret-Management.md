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
- Age keys derived from SSH keys
- System-level key: `/per/system/sops-key.txt`
- Each host has its own age key
- Keys stored persistently in /per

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

### Create System Age Key

```bash
# Create directory for system keys
sudo mkdir -p /per/system

# Convert private SSH key to age private key
sudo ssh-to-age -i ~/.ssh/id_ed25519 -private-key > /per/system/sops-key.txt

# Secure permissions
sudo chmod 600 /per/system/sops-key.txt
sudo chown root:root /per/system/sops-key.txt
```

### Configure .sops.yaml

Edit `.sops.yaml` to add your age public key:

```yaml
keys:
  - &user_key age1... # Your age public key from ssh-to-age

creation_rules:
  - path_regex: secrets/secrets.yaml$
    key_groups:
      - age:
          - *user_key
```

### Initialize Secrets File

```bash
# Set age key environment variable
export SOPS_AGE_KEY=$(cat ~/.ssh/id_ed25519 | ssh-to-age -private-key)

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
export SOPS_AGE_KEY=$(cat ~/.ssh/id_ed25519 | ssh-to-age -private-key)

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

When setting up a new host or user:

```bash
# On new host: generate SSH key
ssh-keygen -t ed25519 -C "host@example.com"

# Convert to age format
ssh-to-age -i ~/.ssh/id_ed25519.pub
# Output: age1new... (copy this)

# Add to .sops.yaml
# Edit .sops.yaml and add new age key

# Re-encrypt secrets for all recipients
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
export SOPS_AGE_KEY=$(cat ~/.ssh/id_ed25519_new | ssh-to-age -private-key)
sops secrets/secrets.yaml

# If successful, remove old key from .sops.yaml
# Re-encrypt without old key
sops updatekeys secrets/secrets.yaml
```

### Update System Key

```bash
# Update system age key file
sudo ssh-to-age -i ~/.ssh/id_ed25519_new -private-key > /per/system/sops-key.txt
sudo chmod 600 /per/system/sops-key.txt

# Rebuild system to use new key
sudo nixos-rebuild switch --flake .
```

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

3. Verify system key file:
```bash
sudo cat /per/system/sops-key.txt
# Should contain: AGE-SECRET-KEY-1...
```

4. Re-export age key:
```bash
export SOPS_AGE_KEY=$(cat ~/.ssh/id_ed25519 | ssh-to-age -private-key)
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

3. Verify system key location:
```nix
# In host configuration
sops.age.keyFile = "/per/system/sops-key.txt";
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
   - Private SSH keys stay in ~/.ssh/
   - Age private keys in /per/system/
   - Add to .gitignore if needed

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

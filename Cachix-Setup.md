# Cachix Setup

Configuration and usage guide for the felixschausberger binary cache.

## Overview

This repository uses Cachix for binary caching to speed up builds and reduce redundant compilation. The personal cache `felixschausberger.cachix.org` stores:

- Custom packages (lumen, vigiland, mcp-nixos, ...)
- System configurations
- Frequently built dependencies

## Benefits

**Faster Builds:**
- Download pre-built binaries instead of compiling
- Significant time savings on CI/CD pipeline
- Faster local development iteration

**Reduced Resource Usage:**
- Less CPU time compiling
- Lower disk I/O
- Reduced GitHub Actions minutes consumption

**Better Contributor Experience:**
- New contributors get fast builds immediately
- No need to compile everything from source
- Consistent build artifacts across environments

## Cache Configuration

### Cache Details

- **Name:** felixschausberger
- **URL:** https://felixschausberger.cachix.org
- **Public Key:** `felixschausberger.cachix.org-1:vCZvKWZ13V7CxC7HjRPqZJTwcKLJaaxYnfQsUIkDFaE=`
- **Compression:** ZSTD
- **Public:** Yes (readable by anyone)

### What Gets Cached

**Automatically cached by CI:**
- Desktop configuration (representative build)
- Custom packages: lumen, vigiland
- Dependencies of above builds

**Manual caching:**
- Other host configurations
- Development shells
- Test builds
- VM images

## Local Setup

### Install Cachix

```bash
# Using nix-shell (temporary)
nix-shell -p cachix

# Or add to system configuration
environment.systemPackages = [ pkgs.cachix ];
```

### Add Cache as Binary Substituter

Add to NixOS configuration:

```nix
# In configuration.nix or host configuration
nix.settings = {
  substituters = [
    "https://cache.nixos.org"
    "https://nix-community.cachix.org"
    "https://felixschausberger.cachix.org"
  ];

  trusted-public-keys = [
    "cache.nixos.org-1:6NCHdD59X431o0gWypbMrAURkbJ16ZPMQFGspcDShjY="
    "nix-community.cachix.org-1:mB9FSh9qf2dCimDSUo8Zy7bkq5CX+/rkCWyvRCYg3Fs="
    "felixschausberger.cachix.org-1:vCZvKWZ13V7CxC7HjRPqZJTwcKLJaaxYnfQsUIkDFaE="
  ];
};
```

Rebuild system:

```bash
sudo nixos-rebuild switch --flake .
```

### Verify Cache Access

```bash
# Test cache availability
curl -I https://felixschausberger.cachix.org

# Check cache contents
cachix use felixschausberger
```

## Using the Cache

### Pulling from Cache

Once configured, cache is used automatically:

```bash
# Build will check cache first
nix build .#lumen

# If in cache: downloads binary
# If not in cache: builds from source
```

### Manual Cache Push

For maintainers with write access:

```bash
# Build and push custom package
nix build .#lumen | cachix push felixschausberger
nix build .#vigiland | cachix push felixschausberger

# Push system configuration
nix build .#nixosConfigurations.desktop.config.system.build.toplevel | cachix push felixschausberger

# Push development shell
nix develop --command echo "done" | cachix push felixschausberger
```

### Push All Packages

```bash
# Build and push all custom packages
nix build .#lumen .#vigiland | cachix push felixschausberger

# Push all host configurations
for host in desktop portable surface hp-probook-wsl; do
  nix build .#nixosConfigurations.$host.config.system.build.toplevel | cachix push felixschausberger
done
```

## CI/CD Integration

### GitHub Actions Configuration

The CI pipeline automatically pushes to cache on main branch:

```yaml
env:
  NIX_CONFIG: |
    extra-substituters = https://felixschausberger.cachix.org
    extra-trusted-public-keys = felixschausberger.cachix.org-1:vCZvKWZ13V7CxC7HjRPqZJTwcKLJaaxYnfQsUIkDFaE=

jobs:
  ci-check:
    steps:
      - name: Setup Cachix
        uses: cachix/cachix-action@v14
        with:
          name: felixschausberger
          authToken: "${{ secrets.CACHIX_AUTH_TOKEN }}"

      - name: Build packages
        run: |
          nix build .#lumen
          nix build .#vigiland

      - name: Push to Cachix
        if: github.ref == 'refs/heads/main'
        run: |
          nix build .#lumen | cachix push felixschausberger
          nix build .#vigiland | cachix push felixschausberger
```

### Cache Behavior

**Pull Requests:**
- Pull from cache
- Do not push to cache
- Test builds in isolation

**Main Branch:**
- Pull from cache
- Build if not cached
- Push successful builds to cache

## For Contributors

### Read-Only Access

Contributors automatically benefit from cache:

1. Clone repository
2. Cache is configured in flake.nix or CI
3. Run builds normally
4. Nix automatically pulls from cache

No authentication required for reading from cache.

### Write Access

Maintainers with write access:

1. Get Cachix auth token from https://app.cachix.org/personal-auth-tokens
2. Store in `~/.config/cachix/cachix.dhall` or use `cachix authtoken <token>`
3. Push builds as shown above

## Cache Management

### Viewing Cache Contents

```bash
# List cached store paths (requires auth)
cachix query felixschausberger

# Check if specific path is cached
nix path-info --store https://felixschausberger.cachix.org /nix/store/...
```

### Cache Statistics

View at https://app.cachix.org/cache/felixschausberger:

- Total size
- Number of store paths
- Compression ratio
- Access statistics

### Cache Retention

Cachix automatically manages cache retention:
- Least recently used (LRU) eviction
- Configurable retention policies
- Manual deletion available

## Troubleshooting

### Cache Not Being Used

**Symptom:** Builds compile from source instead of using cache

**Solutions:**

1. Verify cache configuration:
```bash
nix show-config | grep substituters
nix show-config | grep trusted-public-keys
```

2. Check cache accessibility:
```bash
curl -I https://felixschausberger.cachix.org
```

3. Verify public key matches:
```bash
# Should match: vCZvKWZ13V7CxC7HjRPqZJTwcKLJaaxYnfQsUIkDFaE=
```

4. Force cache check:
```bash
nix build --option substituters "https://felixschausberger.cachix.org" .#lumen
```

### Push Failures

**Symptom:** Cannot push to cache

**Solutions:**

1. Verify authentication:
```bash
cachix authtoken
# Should show configured token
```

2. Check permissions:
```bash
# Verify token has write access at:
# https://app.cachix.org/personal-auth-tokens
```

3. Test with simple build:
```bash
echo "test" | cachix push felixschausberger
```

### Build Still Compiles

**Symptom:** Build compiles despite cache containing the path

**Possible causes:**

1. **Hash mismatch:** Local source differs from cached build
```bash
# Check if source is clean
git status
git diff
```

2. **Different Nix version:** May produce different store paths
```bash
nix --version
```

3. **Impure builds:** Build includes impure elements
```bash
# Remove --impure flag from builds
nix build .#package
```

### Cache Shows Old Version

**Symptom:** Cache has outdated package version

**Solution:**

Rebuild and push:
```bash
# Clean build
nix build .#package --rebuild

# Push to cache
nix build .#package | cachix push felixschausberger
```

## Advanced Configuration

### Multiple Caches

Use multiple caches with priority:

```nix
nix.settings = {
  substituters = [
    "https://cache.nixos.org"                    # Priority 40 (default)
    "https://felixschausberger.cachix.org"       # Priority 41
    "https://nix-community.cachix.org"           # Priority 42
  ];

  trusted-substituters = [
    "https://felixschausberger.cachix.org"
  ];
};
```

Lower priority number = checked first.

### Cache-Only Mode

Force using only cache (no builds):

```bash
# Fail if not in cache
nix build --option substitute true --option build-hook false .#package
```

### Selective Caching

Cache only specific outputs:

```bash
# Push only package, not dependencies
nix build .#package --no-link | cachix push felixschausberger
```

## Best Practices

### For Maintainers

1. **Push successful builds:**
   - Always push main branch builds
   - Push after major updates
   - Push before releases

2. **Keep cache current:**
   - Regular dependency updates
   - Prune old paths
   - Monitor cache size

3. **Document cached packages:**
   - Update this guide when adding packages
   - Note cache requirements in package docs
   - Keep cache contents list current

### For Contributors

1. **Use cache effectively:**
   - Configure cache before first build
   - Don't bypass cache unnecessarily
   - Report cache access issues

2. **Respect cache resources:**
   - Don't push to cache without permission
   - Use `--no-link` for test builds
   - Clean up local store: `nix-collect-garbage`

3. **Contribute improvements:**
   - Suggest packages to cache
   - Report cache performance issues
   - Help keep cache configuration current

## Security Considerations

### Trust Model

**Public cache (felixschausberger):**
- Readable by anyone
- Only authorized users can write
- Public key verification required
- No sensitive data in cache

**What's safe to cache:**
- Public packages
- System configurations (non-secret parts)
- Development shells
- Build artifacts

**Never cache:**
- Secrets or credentials
- Private/proprietary code
- Personal data
- API keys or tokens

### Verification

Nix verifies all cache content:
- Cryptographic signatures checked
- Public key must match trusted keys
- Hash verification on download
- Automatic rejection of invalid content

### Access Control

**Read access:** Public (no authentication)
**Write access:** Requires auth token with write permission

Manage access at: https://app.cachix.org/cache/felixschausberger

## Additional Resources

- [Cachix Documentation](https://docs.cachix.org/)
- [Nix Binary Cache](https://nixos.org/manual/nix/stable/package-management/binary-cache.html)
- [CI/CD Configuration](../../.github/workflows/ci.yml)
- [Contributing Guide](Contributing)
- [Main README](../../)

## Cache Status

Current cache configuration:

- **Status:** Active
- **Last Updated:** Check [Cachix Dashboard](https://app.cachix.org/cache/felixschausberger)
- **Total Paths:** View on dashboard
- **Cache Size:** View on dashboard
- **Retention:** LRU eviction enabled

Monitor cache health and usage statistics at the Cachix dashboard.

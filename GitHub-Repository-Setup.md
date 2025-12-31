# GitHub Repository Setup

Required GitHub repository settings for automated workflows and CI/CD operations.

## Overview

This configuration uses automated workflows for dependency updates, security scanning, and continuous integration. The following settings enable these automations to function correctly.

## Required Settings

### 1. Enable Auto-Merge

Auto-merge allows pull requests to merge automatically when all required checks pass.

**Configuration:**
1. Navigate to repository Settings
2. Go to General → Pull Requests
3. Check "Allow auto-merge"

**Used by:**
- Weekly dependency updates (auto-merges when Garnix CI passes)
- Jujutsu workflow with `auto-merge` label

### 2. Branch Protection Rules

Protect the main branch from direct pushes and require status checks.

**Configuration:**
1. Navigate to Settings → Branches
2. Click "Add rule" or "Edit" existing rule
3. Branch name pattern: `main`
4. Configure the following:

**Required settings:**
- Require a pull request before merging
  - Require approvals: 0 (for automated PRs)
  - Dismiss stale pull request approvals when new commits are pushed
- Require status checks to pass before merging
  - Require branches to be up to date before merging
  - Status checks that are required:
    - `garnix` (Garnix CI builds)
    - `Security Scan` (Trivy vulnerability scanning)
    - `Quick Validation` (prek hooks and flake checks)
- Do not allow bypassing the above settings

**Optional but recommended:**
- Require conversation resolution before merging
- Require signed commits
- Include administrators (optional, allows emergency fixes)

### 3. GitHub Actions Permissions

Allow GitHub Actions to create and manage pull requests.

**Configuration:**
1. Navigate to Settings → Actions → General
2. Under "Workflow permissions":
   - Select "Read and write permissions"
   - Check "Allow GitHub Actions to create and approve pull requests"

**Used by:**
- Weekly dependency update workflow
- Auto-merge workflow
- Security scanning workflows

### 4. Garnix Integration

Install Garnix GitHub App for CI builds.

**Setup:**
1. Visit https://garnix.io
2. Click "Sign in with GitHub"
3. Install the Garnix GitHub App
4. Grant access to the nixos repository
5. Garnix automatically detects `garnix.yaml` configuration

**Configuration file:** `garnix.yaml` in repository root

**What Garnix builds:**
- All NixOS system configurations (`nixosConfigurations.*`)
- All custom packages (`packages.x86_64-linux.*`)
- All tests (`checks.x86_64-linux.*`)
- Excludes development shells

**Binary cache:**
- Public cache: https://cache.garnix.io
- Public key: `cache.garnix.io:CTFPyKSLcx5RMJKfLo5EEPUObbA78b0YQ2DTCJXqr9g=`
- Already configured in `flake.nix` and CI workflows

## Workflow Configuration

### Weekly Dependency Updates

File: `.github/workflows/weekly-updates.yml`

**Schedule:** Every Sunday at midnight UTC

**Process:**
1. Updates `flake.lock` to latest input versions
2. Creates PR on `weekly-updates` branch
3. Adds `auto-merge` label
4. Garnix CI validates all configurations
5. If all checks pass: PR auto-merges
6. If checks fail: PR remains open for manual review

**Manual trigger:**
```bash
gh workflow run weekly-updates.yml
```

### CI Pipeline

File: `.github/workflows/ci.yml`

**Triggers:**
- Push to `main` or `dev` branches
- Pull requests to `main` branch
- Manual workflow dispatch

**Jobs:**
- Security scanning (Trivy, TruffleHog)
- Quick validation (prek hooks, flake structure, fish syntax)
- Deployment readiness checks

### Auto-Merge

File: `.github/workflows/auto-merge.yml`

**Triggers:**
- PRs with `auto-merge` label
- After status checks complete

**Conditions:**
- All required checks must pass
- PR must have `auto-merge` label
- Author must be repository member or automated workflow

## Troubleshooting

### Auto-merge Not Working

**Symptoms:**
- PR has `auto-merge` label
- All checks passed
- PR not merging automatically

**Solutions:**
1. Verify auto-merge is enabled in repository settings
2. Check branch protection rules require the correct status checks
3. Ensure GitHub Actions has write permissions
4. Verify PR author is authorized (repository member or workflow bot)
5. Check workflow logs for errors:
   ```bash
   gh run list --workflow=auto-merge.yml
   gh run view <run-id> --log
   ```

### Garnix Builds Failing

**Symptoms:**
- Garnix status check failing
- Build errors in Garnix logs

**Solutions:**
1. Check Garnix dashboard: https://app.garnix.io
2. Review build logs for specific errors
3. Test locally:
   ```bash
   nix flake check
   sudo nixos-rebuild test --flake .
   ```
4. Common issues:
   - Cache timeout (R2 storage issues): Retry build
   - Evaluation errors: Fix Nix syntax in configuration
   - Build failures: Check package versions and dependencies

### Weekly Updates Not Creating PRs

**Symptoms:**
- Scheduled workflow runs
- No PR created
- No errors in logs

**Likely cause:** Flake inputs already up to date

**Verification:**
```bash
# Check if updates are available
nix flake update --dry-run

# Check workflow logs
gh run list --workflow=weekly-updates.yml
gh run view <run-id> --log
```

**Manual trigger:**
```bash
# Run update workflow manually
gh workflow run weekly-updates.yml

# Or update locally
nix flake update
git add flake.lock
git commit -m "chore: update flake inputs"
git push
```

### Permission Errors in Workflows

**Symptoms:**
- Workflow fails with permission denied
- Cannot create PR or enable auto-merge

**Solutions:**
1. Verify GitHub Actions permissions (Settings → Actions → General)
2. Check workflow permissions in YAML file:
   ```yaml
   permissions:
     contents: write
     pull-requests: write
   ```
3. Ensure `GITHUB_TOKEN` has required scopes

## Security Considerations

### Secret Scanning

**TruffleHog** scans for exposed secrets in:
- Committed code
- Pull request changes
- Historical commits

**Action required if secrets detected:**
1. Remove secrets from code
2. Use sops-nix for secret management (see [Secret Management](Secret-Management))
3. Rotate exposed credentials immediately
4. Update `.gitignore` to prevent future exposure

### Vulnerability Scanning

**Trivy** scans for:
- Security vulnerabilities in dependencies
- Misconfigurations
- License compliance issues

**Results:**
- Published to GitHub Security tab
- Workflow fails on critical/high severity issues
- Review findings and update dependencies

### Branch Protection

Branch protection prevents:
- Direct pushes to main branch
- Merging without review (for manual PRs)
- Merging with failing checks
- Force pushes that rewrite history

**Emergency override:**
- Administrators can bypass if enabled in settings
- Use only for critical fixes
- Document reason in commit message

## Maintenance Schedule

### Automated
- Weekly dependency updates (Sunday midnight UTC)
- Security scans on every push/PR
- Garnix builds on every push/PR

### Manual
- Review Garnix build statistics monthly
- Audit GitHub Actions usage monthly (free tier: 2000 minutes/month)
- Review and close stale PRs/issues quarterly
- Rotate GitHub tokens/secrets annually

## Additional Resources

- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [Garnix Documentation](https://garnix.io/docs)
- [Branch Protection Rules](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)
- [Auto-merge Documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/automatically-merging-a-pull-request)

## Related Documentation

- [Contributing](Contributing) - Development workflow and guidelines
- [Cachix Setup](Cachix-Setup) - Binary cache configuration
- [Installation](Installation) - Initial repository setup

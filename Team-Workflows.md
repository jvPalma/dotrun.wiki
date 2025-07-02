# Team Workflows

[← Script Development](Script-Development.md) | [Home](Home.md) | [Configuration Management →](Configuration-Management.md)

---

## Table of Contents
- [Team Collaboration Overview](#team-collaboration-overview)
- [Collections Management](#collections-management)
- [Sharing Strategies](#sharing-strategies)
- [Version Control](#version-control)
- [Team Standards](#team-standards)
- [Conflict Resolution](#conflict-resolution)
- [Best Practices](#best-practices)
- [Next Steps](#next-steps)

> **👥 Team Setup Guide**  
> First time setting up DotRun for your team? Follow this path:  
> [Installation](Installation-Guide.md) → [User Guide](User-Guide.md) → [Script Development](Script-Development.md) → **Team Workflows**  
> See [Script Examples](Script-Examples.md#team-examples) for ready-to-share team scripts

## Team Collaboration Overview

DotRun enables teams to share scripts while maintaining personal customizations:

### Key Concepts

1. **Personal Workspace**: `~/.config/dotrun/` - Your local scripts
2. **Collections**: Shareable script bundles
3. **Categories**: Organizational structure
4. **Git Integration**: Version control for all scripts

### Collaboration Model

```
Team Repository          Personal Workspace
┌─────────────┐         ┌──────────────────┐
│ Shared      │ import  │ ~/.config/dotrun │
│ Collections ├────────▶│ ├── bin/         │
│             │         │ ├── collections/ │
└─────────────┘         │ └── docs/        │
                        └──────────────────┘
```

## Collections Management

### Creating Collections

Package scripts for team sharing:

```bash
# Create a collection from a category
drun collection create git-tools --category git/

# Create from specific scripts
drun collection create deploy-scripts \
    deploy/staging \
    deploy/production \
    deploy/rollback

# Create with documentation
drun collection create dev-toolkit \
    --category dev/ \
    --docs dev-toolkit.md
```

### Collection Structure

```
git-tools-collection/
├── manifest.json
├── scripts/
│   ├── branch-cleanup
│   ├── quick-commit
│   └── pr-create
├── docs/
│   └── git-tools.md
└── README.md
```

### Exporting Collections

```bash
# Export to file
drun collection export git-tools ~/shared/git-tools.tar.gz

# Export with dependencies
drun collection export dev-tools ~/dev-tools.tar.gz --include-deps

# Export with metadata
drun collection export deploy-kit ~/deploy-kit.tar.gz \
    --author "Team Name" \
    --version "1.0.0"
```

### Importing Collections

```bash
# Import a collection
drun collection import ~/shared/git-tools.tar.gz

# Import with prefix (avoid conflicts)
drun collection import ~/utils.tar.gz --prefix team-

# Preview before importing
drun collection import ~/new-tools.tar.gz --dry-run
```

### Managing Collections

```bash
# List installed collections
drun collection list

# Show collection details
drun collection info git-tools

# Update a collection
drun collection update git-tools ~/git-tools-v2.tar.gz

# Remove a collection
drun collection remove git-tools
```

## Sharing Strategies

### 1. Centralized Repository

Create a team repository for shared scripts:

```bash
# Team repository structure
team-dotrun/
├── collections/
│   ├── git-tools.tar.gz
│   ├── deploy-scripts.tar.gz
│   └── dev-utils.tar.gz
├── docs/
│   └── team-standards.md
├── install-team.sh
└── README.md
```

Team installation script:
```bash
#!/usr/bin/env bash
# install-team.sh

# Install DotRun if needed
if ! command -v drun &> /dev/null; then
    bash <(curl -fsSL https://raw.githubusercontent.com/jvPalma/dotrun/master/install.sh)
fi

# Import team collections
for collection in collections/*.tar.gz; do
    echo "Importing $(basename "$collection")..."
    drun collection import "$collection"
done

echo "Team scripts installed!"
```

### 2. Git Submodules

Use Git submodules for script sharing:

```bash
# In team repository
cd ~/.config/dotrun
git submodule add https://github.com/team/shared-scripts shared

# Link shared scripts
ln -s shared/git/* bin/git/
```

### 3. Direct Git Integration

Share the entire DotRun workspace:

```bash
# Initialize team repository
cd ~/.config/dotrun
git remote add team https://github.com/team/dotrun-scripts
git fetch team
git checkout -b team-scripts team/main

# Merge team scripts
git checkout main
git merge team-scripts --allow-unrelated-histories
```

## Version Control

### Git Workflow

```bash
# Initial setup
cd ~/.config/dotrun
git init
git add .
git commit -m "Initial DotRun setup"

# Add team remote
git remote add team https://github.com/team/dotrun-scripts

# Create branches for different contexts
git checkout -b personal
git checkout -b team-shared
```

### Commit Conventions

Use clear commit messages:

```bash
# Good commit messages
git commit -m "Add: git/branch-cleanup script for removing merged branches"
git commit -m "Fix: deploy/staging - correct environment variable"
git commit -m "Update: docker/build - add multi-arch support"
git commit -m "Docs: Add troubleshooting section to deploy scripts"
```

### Syncing Changes

```bash
# Pull team updates
git fetch team
git merge team/main

# Push personal scripts to team
git checkout team-shared
git cherry-pick <commit-hash>
git push team team-shared:feature/new-script
```

## Team Standards

### Naming Conventions

Establish consistent naming:

```
Category/
├── verb-noun           # Actions: build-image, deploy-app
├── noun-verb           # Resources: server-restart, db-backup
└── feature-action      # Features: auth-setup, cache-clear
```

### Documentation Requirements

Enforce documentation standards:

```bash
### DOC
# Script: category/script-name
# Author: Team Member Name
# Date: 2024-01-01
# Version: 1.0.0
#
# Description:
#   What this script does and why it exists
#
# Team Notes:
#   - Requires VPN connection
#   - Uses shared credentials from vault
#
# [Rest of standard documentation]
### DOC
```

### Code Review Process

```bash
# Create review branch
git checkout -b review/new-deploy-script

# Add script
drun add deploy/new-feature

# Push for review
git push origin review/new-deploy-script

# After approval, merge to team branch
git checkout team-shared
git merge review/new-deploy-script
```

## Conflict Resolution

### Handling Name Conflicts

When importing collections with conflicting names:

```bash
# Option 1: Use prefix
drun collection import tools.tar.gz --prefix external-

# Option 2: Skip conflicts
drun collection import tools.tar.gz --skip-existing

# Option 3: Force overwrite (careful!)
drun collection import tools.tar.gz --force
```

### Merging Changes

Handle Git conflicts in scripts:

```bash
# See conflicts
git status

# Edit conflicted script
drun edit deploy/staging

# Resolve and commit
git add bin/deploy/staging
git commit -m "Merge: Resolve staging deploy conflicts"
```

### Version Management

Track script versions:

```bash
# In script header
### DOC
# Version: 2.1.0
# Changelog:
#   2.1.0 - Add multi-region support
#   2.0.0 - Breaking change: new config format
#   1.0.0 - Initial version
### DOC
```

## Best Practices

### 1. Clear Ownership

Define script ownership:

```bash
# In script documentation
### DOC
# Maintainer: @teamember
# Team: Platform Team
# Slack: #platform-support
### DOC
```

### 2. Testing Requirements

Establish testing standards:

```bash
# Test before sharing
./test/run-all-tests.sh

# Include tests with collections
drun collection create tools --include-tests
```

### 3. Security Guidelines

- Never commit credentials
- Use environment variables
- Document required permissions
- Review scripts before importing

### 4. Communication

```bash
# Add team notifications
cat >> ~/.config/dotrun/bin/deploy/production << 'EOF'
# Notify team
slack-notify "#deployments" "Production deploy started by $(whoami)"
EOF
```

### 5. Documentation

Maintain team documentation:

```bash
# Create team guide
drun doc create team-onboarding

# Document shared utilities
drun doc create shared-libraries

# Keep changelog
drun doc create changelog
```

## Next Steps

Now that you understand team workflows:

1. **Set Up Configuration**: Learn [Configuration Management](Configuration-Management.md)
2. **Manage Documentation**: Explore [Documentation System](Documentation-System.md)
3. **Implement Standards**: Review [Script Development](Script-Development.md)
4. **Handle Aliases**: Set up [Alias Management](Alias-Management.md)
5. **See Examples**: Check [Team Examples](Script-Examples.md#team-examples)

---

[← Script Development](Script-Development.md) | [Configuration Management →](Configuration-Management.md) | [Top ↑](#team-workflows)
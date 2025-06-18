# Team Collaboration Guide

DotRun's team collaboration features enable seamless sharing of scripts across teams while maintaining separation between personal configurations and shared tooling. This guide covers everything from basic collection management to advanced team workflows.

## Overview

Team collaboration in DotRun works through **script collections** - organized repositories of scripts that teams can import, use, and maintain together. Collections are separate from personal scripts, allowing teams to share tools without exposing individual configurations.

### Key Concepts

- **Collections**: Git repositories containing organized team scripts
- **Import/Export**: Methods to share collections between team members
- **Namespacing**: Each collection has its own namespace to avoid conflicts
- **Metadata**: Collections include descriptions, dependencies, and team information

## Quick Start for Teams

### For Team Administrators

1. **Create a team collection repository**
2. **Populate it with useful scripts**
3. **Share the repository URL with team members**

### For Team Members

1. **Import the team collection**
2. **Use team scripts with namespacing**
3. **Contribute back improvements**

## Creating Team Collections

### Setting Up a New Collection

As a team administrator, create a new collection repository:

```bash
# Create collection directory
mkdir company-devops-scripts
cd company-devops-scripts

# Initialize collection structure
mkdir -p bin docs helpers
touch .drun-collection.yml README.md

# Create collection metadata
cat > .drun-collection.yml << 'EOF'
name: "DevOps Team Scripts"
version: "1.0.0"
description: "Essential DevOps tools and deployment scripts"
author: "DevOps Team"
team: "Company DevOps"
maintainers:
  - "devops@company.com"
dependencies:
  - git
  - docker
  - kubectl
  - aws-cli
categories:
  - deployment
  - monitoring
  - backup
  - infrastructure
EOF

# Initialize git repository
git init
git add .
git commit -m "Initialize DevOps scripts collection"

# Add remote repository
git remote add origin git@github.com:company/devops-scripts.git
git push -u origin main
```

### Collection Structure

A well-organized collection follows this structure:

```
company-devops-scripts/
├── .drun-collection.yml          # Collection metadata
├── README.md                     # Collection overview
├── bin/                          # Executable scripts
│   ├── deployment/
│   │   ├── deploy-staging.sh
│   │   ├── deploy-production.sh
│   │   └── rollback.sh
│   ├── monitoring/
│   │   ├── health-check.sh
│   │   └── alert-setup.sh
│   └── backup/
│       ├── database-backup.sh
│       └── backup-restore.sh
├── docs/                         # Documentation
│   ├── deployment/
│   │   ├── deploy-staging.md
│   │   ├── deploy-production.md
│   │   └── rollback.md
│   └── monitoring/
│       ├── health-check.md
│       └── alert-setup.md
└── helpers/                      # Shared utilities
    ├── aws-utils.sh
    ├── docker-utils.sh
    └── k8s-utils.sh
```

### Adding Scripts to Collections

Use DotRun's built-in tools to add scripts:

```bash
# Navigate to your collection
cd company-devops-scripts

# Add new scripts using DotRun (creates proper structure)
drun add deployment/deploy-staging
drun add monitoring/health-check
drun add backup/database-backup

# Edit scripts
drun edit deployment/deploy-staging
drun edit:docs deployment/deploy-staging

# Test scripts locally
drun deployment/deploy-staging --dry-run
```

### Collection Metadata (.drun-collection.yml)

The metadata file provides important information about your collection:

```yaml
# Basic Information
name: "Frontend Development Tools"
version: "2.1.0"
description: "React/Vue.js development utilities and build tools"
author: "Frontend Team"
team: "Engineering - Frontend"

# Maintainer Information
maintainers:
  - "frontend-team@company.com"
  - "john.doe@company.com"

# Dependencies (tools required for scripts to work)
dependencies:
  - node
  - npm
  - git
  - docker

# Optional dependencies (enhance functionality but not required)
optional_dependencies:
  - yarn
  - jest
  - cypress

# Categories for organization
categories:
  - build
  - testing
  - deployment
  - development

# Minimum DotRun version required
min_dotrun_version: "2.0.0"

# Environment requirements
environments:
  - development
  - staging
  - production

# Additional metadata
homepage: "https://wiki.company.com/frontend-tools"
repository: "https://github.com/company/frontend-tools"
license: "MIT"
```

## Importing and Using Collections

### Importing Collections

Team members can import collections using various methods:

```bash
# Import from git repository (most common)
drun import https://github.com/company/devops-scripts.git devops

# Import from git with specific branch
drun import https://github.com/company/scripts.git#develop dev-tools

# Import from private repository (SSH)
drun import git@github.com:company/private-scripts.git private-tools

# Import from local directory (for testing)
drun import /path/to/local/collection local-test

# Import with custom namespace
drun import https://github.com/team/utils.git team-utilities
```

### Using Imported Collections

Once imported, use collection scripts with namespacing:

```bash
# List all available scripts including collections
drun -L

# List scripts in specific collection
drun -L devops/

# Run collection scripts
drun devops/deploy-staging
drun devops/database-backup production

# Get help for collection scripts
drun help devops/deploy-staging

# Show collection information
drun collections info devops
```

### Managing Collections

```bash
# List all imported collections
drun collections list

# Show detailed collection information
drun collections list:details

# Update a collection (re-import)
drun collections update devops

# Remove a collection
drun collections remove old-tools

# Show collection status
drun collections status devops
```

## Team Workflow Examples

### Development Team Workflow

**Scenario**: A development team with shared build, test, and deployment scripts.

#### 1. Team Administrator Setup

```bash
# Create team collection
mkdir team-dev-tools
cd team-dev-tools

# Set up structure
drun add build/frontend
drun add build/backend
drun add test/run-all
drun add deploy/staging
drun add deploy/production

# Add team-specific helpers
drun add utils/setup-env
drun add utils/cleanup-branches

# Document each script
drun edit:docs build/frontend
drun edit:docs test/run-all
drun edit:docs deploy/staging

# Version control
git init
git add .
git commit -m "Initial dev tools collection"
git remote add origin git@github.com:company/dev-tools.git
git push -u origin main
```

#### 2. Team Member Usage

```bash
# New team member setup
drun import git@github.com:company/dev-tools.git dev

# Daily workflow
drun dev/setup-env                    # Set up development environment
drun dev/build/frontend               # Build frontend
drun dev/test/run-all                 # Run all tests
drun dev/deploy/staging               # Deploy to staging

# Check available tools
drun -L dev/                          # List team tools
drun help dev/deploy/production       # Get deployment help
```

#### 3. Contributing Back

```bash
# Create new utility script
cd ~/.config/dotrun/collections/dev
drun add utils/database-reset

# Edit and test
drun edit utils/database-reset
drun utils/database-reset --dry-run

# Contribute back to team
git add bin/utils/database-reset.sh docs/utils/database-reset.md
git commit -m "Add database reset utility"
git push origin main

# Team members update their collections
drun collections update dev
```

### Multi-Team Organization

**Scenario**: Large organization with multiple teams sharing different script collections.

```bash
# DevOps team scripts
drun import git@github.com:company/devops-scripts.git ops

# Frontend team scripts  
drun import git@github.com:company/frontend-tools.git frontend

# Backend team scripts
drun import git@github.com:company/backend-tools.git backend

# Security team scripts
drun import git@github.com:company/security-tools.git security

# Quality Assurance scripts
drun import git@github.com:company/qa-automation.git qa

# Use scripts from different teams
drun ops/deploy-to-staging
drun frontend/build-components
drun backend/run-migrations
drun security/vulnerability-scan
drun qa/run-integration-tests
```

### Environment-Specific Collections

```bash
# Development environment scripts
drun import git@github.com:company/scripts.git#dev-branch dev-env

# Staging environment scripts
drun import git@github.com:company/scripts.git#staging-branch staging-env

# Production environment scripts (restricted access)
drun import git@github.com:company/prod-scripts.git prod-env

# Use environment-specific scripts
drun dev-env/setup-local-db
drun staging-env/deploy-for-testing
drun prod-env/emergency-rollback    # Only if you have access
```

## Advanced Collection Management

### Collection Versioning

Collections can use Git tags for versioning:

```bash
# Create version tags in your collection repository
git tag -a v1.0.0 -m "Initial stable release"
git tag -a v1.1.0 -m "Added monitoring scripts"
git push origin --tags

# Import specific version
drun import https://github.com/company/tools.git#v1.0.0 tools-v1

# Update to newer version
drun collections remove tools-v1
drun import https://github.com/company/tools.git#v1.1.0 tools-v1
```

### Private Collections

For sensitive or proprietary scripts:

```bash
# Use SSH URLs for private repositories
drun import git@github.com:company/private-tools.git private

# Or HTTPS with authentication
drun import https://token@github.com/company/private-tools.git private

# Set up SSH key for seamless access
ssh-keygen -t rsa -b 4096 -C "your-email@company.com"
ssh-add ~/.ssh/id_rsa
# Add public key to GitHub/GitLab
```

### Collection Dependencies

Handle script dependencies using the collection metadata:

```yaml
# In .drun-collection.yml
dependencies:
  - docker
  - kubectl
  - aws-cli
  - jq

optional_dependencies:
  - helm
  - terraform
```

```bash
# DotRun can check dependencies before running scripts
drun ops/deploy-k8s
# Output: "Warning: kubectl not found. Install with: apt install kubectl"
```

### Cross-Collection Scripts

Scripts in one collection can reference scripts from another:

```bash
#!/bin/bash
# In devops/deploy-full-stack.sh

# Use frontend build script
drun frontend/build-app

# Use backend deployment
drun backend/deploy-api

# Use monitoring setup
drun monitoring/setup-alerts
```

## Collection Best Practices

### Organization Guidelines

1. **Consistent Naming**: Use clear, descriptive names for scripts and categories
2. **Logical Structure**: Group related scripts into subdirectories
3. **Documentation**: Every script should have corresponding documentation
4. **Version Control**: Use semantic versioning for collection releases
5. **Testing**: Include test scripts and validation tools

### Security Considerations

1. **Access Control**: Use private repositories for sensitive scripts
2. **Credential Management**: Never hardcode credentials in scripts
3. **Review Process**: Implement code review for collection changes
4. **Audit Trail**: Maintain clear commit history and change logs

### Maintenance Workflow

1. **Regular Updates**: Keep collections updated with latest improvements
2. **Deprecation Policy**: Clearly communicate when scripts are deprecated
3. **Backward Compatibility**: Maintain compatibility when possible
4. **Issue Tracking**: Use repository issues for bug reports and feature requests

## Troubleshooting Team Collections

### Common Issues

#### Collection Import Failures

```bash
# Check network connectivity
ping github.com

# Verify repository access
git clone https://github.com/company/scripts.git /tmp/test-clone

# Check SSH key setup for private repos
ssh -T git@github.com

# Import with verbose output for debugging
drun import --verbose https://github.com/company/scripts.git team
```

#### Script Execution Issues

```bash
# Check script permissions
ls -la ~/.config/dotrun/collections/team/bin/

# Fix permissions if needed
find ~/.config/dotrun/collections/team/bin -name "*.sh" -exec chmod +x {} \;

# Check dependencies
drun collections info team
# Look at dependencies section

# Test script in isolation
cd ~/.config/dotrun/collections/team
./bin/problematic-script.sh
```

#### Collection Conflicts

```bash
# List all collections to identify conflicts
drun collections list:details

# Remove conflicting collection
drun collections remove conflicting-name

# Re-import with different namespace
drun import <source> new-namespace
```

### Getting Help

1. **Collection Issues**: Contact collection maintainers listed in `.drun-collection.yml`
2. **Import Problems**: Check repository access and network connectivity
3. **Script Bugs**: Report issues to collection repository
4. **DotRun Issues**: Check main DotRun documentation and GitHub issues

## Migration and Legacy Support

### Migrating from Other Systems

If your team currently uses other script sharing methods:

```bash
# From shared network drives
drun export /shared/network/scripts team-legacy

# From wiki documentation (manual conversion)
# Create collection structure and copy scripts manually

# From other Git repositories
drun import https://old-system.com/scripts.git legacy-tools
```

### Maintaining Multiple Versions

```bash
# Keep multiple versions for compatibility
drun import git@github.com:team/scripts.git#v1.x tools-v1
drun import git@github.com:team/scripts.git#v2.x tools-v2

# Gradually migrate scripts to newer version
drun tools-v1/legacy-deploy     # Old version
drun tools-v2/deploy           # New version
```

---

**Next Steps:**
- [Dotfile Manager Integration](Dotfile-Manager-Integration) - Integrate with your personal dotfiles
- [Script Development Guide](Script-Development-Guide) - Learn to create robust scripts
- [Best Practices](Best-Practices) - Follow recommended patterns and conventions
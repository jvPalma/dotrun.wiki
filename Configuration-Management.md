# Configuration Management

[← Developer Experience](Developer-Experience.md) | [Home](Home.md) | [Alias Management →](Alias-Management.md)

---

## Table of Contents
- [Overview](#overview)
- [Environment Variables](#environment-variables)
- [Configuration Files](#configuration-files)
- [Global Settings](#global-settings)
- [API Keys and Secrets](#api-keys-and-secrets)
- [Project Configuration](#project-configuration)
- [Best Practices](#best-practices)
- [Next Steps](#next-steps)

## Overview

DotRun provides flexible configuration management:

- **Environment Variables**: Global and script-specific variables
- **Configuration Files**: Structured settings and preferences
- **Secrets Management**: Secure handling of sensitive data
- **Project Settings**: Per-project configurations

## Environment Variables

### DotRun Variables

DotRun provides these built-in variables:

```bash
DRUN_HOME          # DotRun home directory (~/.config/dotrun)
DRUN_BIN           # Scripts directory (~/.config/dotrun/bin)
DRUN_DOCS          # Documentation directory
DRUN_SCRIPT        # Currently executing script name
DRUN_CATEGORY      # Current script category
DRUN_VERSION       # DotRun version
```

### Custom Variables

Set global variables for all scripts:

```bash
# ~/.config/dotrun/env
export API_BASE_URL="https://api.example.com"
export DEFAULT_REGION="us-east-1"
export ENABLE_DEBUG=false
export TEAM_SLACK="#dev-notifications"
```

Load in scripts:
```bash
#!/usr/bin/env bash
# Source global environment
source "$DRUN_HOME/env"

# Use variables
curl "$API_BASE_URL/endpoint"
```

### Category Variables

Set variables for specific categories:

```bash
# ~/.config/dotrun/bin/deploy/env
export DEPLOY_USER="deploy"
export DEPLOY_KEY="~/.ssh/deploy_key"
export HEALTH_CHECK_TIMEOUT=300
export ROLLBACK_ENABLED=true
```

Scripts in the category automatically load these:
```bash
# In deploy/production script
echo "Deploying as $DEPLOY_USER"  # Variable available
```

## Configuration Files

### Main Configuration

Create a central configuration file:

```bash
# ~/.config/dotrun/config
# DotRun Configuration

# Editor Settings
DRUN_EDITOR="code"
DRUN_EDITOR_WAIT=true

# Shell Settings
DRUN_SHELL="/bin/bash"
DRUN_SHELL_OPTS="-euo pipefail"

# Linting
DRUN_LINT_ENABLED=true
DRUN_LINT_LEVEL="warning"
DRUN_SHELLCHECK_OPTS="-x"

# Git Integration
DRUN_AUTO_COMMIT=true
DRUN_COMMIT_PREFIX="DotRun:"

# Display Settings
DRUN_COLOR_OUTPUT=true
DRUN_VERBOSE_LIST=false
DRUN_SHOW_HIDDEN=false
```

### YAML Configuration

For complex configurations, use YAML:

```yaml
# ~/.config/dotrun/config.yml
---
editor:
  command: code
  wait: true
  
shell:
  binary: /bin/bash
  options:
    - -e
    - -u
    - -o
    - pipefail

linting:
  enabled: true
  level: warning
  shellcheck:
    exclude:
      - SC2034  # Unused variables
      - SC2154  # Referenced but not assigned

features:
  auto_commit: true
  completions: enhanced
  aliases: true
  
categories:
  deploy:
    require_confirmation: true
    notification_webhook: "${SLACK_WEBHOOK}"
  
  test:
    parallel_execution: true
    timeout: 300
```

Load YAML in scripts:
```bash
#!/usr/bin/env bash
# Requires: yq or python yaml

# Load with yq
EDITOR=$(yq '.editor.command' "$DRUN_HOME/config.yml")

# Load with Python
EDITOR=$(python3 -c "
import yaml
with open('$DRUN_HOME/config.yml') as f:
    config = yaml.safe_load(f)
print(config['editor']['command'])
")
```

### JSON Configuration

Alternative JSON format:

```json
{
  "editor": {
    "command": "code",
    "wait": true
  },
  "deployment": {
    "environments": {
      "staging": {
        "url": "https://staging.example.com",
        "branch": "develop"
      },
      "production": {
        "url": "https://example.com",
        "branch": "main"
      }
    }
  }
}
```

Load JSON:
```bash
# Using jq
URL=$(jq -r '.deployment.environments.staging.url' "$DRUN_HOME/config.json")

# Using Python
URL=$(python3 -c "
import json
with open('$DRUN_HOME/config.json') as f:
    config = json.load(f)
print(config['deployment']['environments']['staging']['url'])
")
```

## Global Settings

### User Preferences

Store user-specific preferences:

```bash
# ~/.config/dotrun/preferences
# User preferences (git-ignored)

# Personal settings
PREFERRED_BROWSER="firefox"
PREFERRED_TERMINAL="alacritty"

# Development
LOCAL_DEV_PORT=3000
LOCAL_API_PORT=8080

# Notifications
DESKTOP_NOTIFICATIONS=true
SOUND_ALERTS=false
```

### Team Settings

Shared team configuration:

```bash
# ~/.config/dotrun/team.conf
# Team configuration (git-tracked)

# Team Standards
CODE_STYLE="prettier"
TEST_FRAMEWORK="jest"
COVERAGE_THRESHOLD=80

# Infrastructure
AWS_REGION="us-east-1"
GCP_PROJECT="team-project"
DOCKER_REGISTRY="registry.team.com"

# Communication
TEAM_CHANNEL="#team-dev"
ONCALL_WEBHOOK="https://oncall.team.com/webhook"
```

## API Keys and Secrets

### Secure Storage

Never commit secrets. Use these methods:

#### 1. Environment File (Git-Ignored)

```bash
# ~/.config/dotrun/.env.secrets
# Add to .gitignore!

export API_KEY="sk-1234567890abcdef"
export DATABASE_PASSWORD="super-secret-password"
export AWS_SECRET_ACCESS_KEY="aws-secret-key"
```

Load securely:
```bash
# In script
if [[ -f "$DRUN_HOME/.env.secrets" ]]; then
    source "$DRUN_HOME/.env.secrets"
fi
```

#### 2. System Keychain

Use system keychains:

```bash
# macOS Keychain
security add-generic-password \
    -a "$USER" \
    -s "dotrun-api-key" \
    -w "your-api-key"

# Retrieve in script
API_KEY=$(security find-generic-password \
    -a "$USER" \
    -s "dotrun-api-key" \
    -w)

# Linux Secret Service
secret-tool store \
    --label="DotRun API Key" \
    service dotrun \
    username api

# Retrieve
API_KEY=$(secret-tool lookup service dotrun username api)
```

#### 3. Encrypted Files

Use GPG for encryption:

```bash
# Encrypt secrets
gpg --encrypt --recipient your@email.com \
    -o ~/.config/dotrun/secrets.gpg \
    ~/.config/dotrun/.env.secrets

# Decrypt in script
eval "$(gpg --decrypt ~/.config/dotrun/secrets.gpg 2>/dev/null)"
```

### Secret Validation

Validate secrets are available:

```bash
#!/usr/bin/env bash
# Check required secrets

check_secret() {
    local name="$1"
    local var="${!name}"
    
    if [[ -z "$var" ]]; then
        echo "Error: $name is not set" >&2
        echo "Please set $name in ~/.config/dotrun/.env.secrets" >&2
        return 1
    fi
}

# Validate all required secrets
check_secret "API_KEY" || exit 1
check_secret "DATABASE_URL" || exit 1
check_secret "SMTP_PASSWORD" || exit 1
```

## Project Configuration

### Project Detection

Auto-detect project context:

```bash
# ~/.config/dotrun/hooks/detect-project
#!/usr/bin/env bash

# Detect by git remote
if git remote -v | grep -q "github.com:myorg"; then
    export DRUN_PROJECT="myorg"
    export DRUN_PROJECT_TYPE="work"
fi

# Detect by directory
case "$PWD" in
    */personal/*)
        export DRUN_PROJECT_TYPE="personal"
        ;;
    */work/*)
        export DRUN_PROJECT_TYPE="work"
        ;;
esac

# Load project config
if [[ -f ".drun/config" ]]; then
    source ".drun/config"
fi
```

### Project-Specific Scripts

Enable project scripts:

```bash
# In project: .drun/config
DRUN_PROJECT_NAME="awesome-app"
DRUN_PROJECT_SCRIPTS=".drun/scripts"

# Project-specific variables
API_ENDPOINT="http://localhost:3000"
DATABASE_NAME="awesome_app_dev"
```

Project script example:
```bash
# .drun/scripts/test
#!/usr/bin/env bash
# Run project tests with DotRun integration

# Use project config
echo "Testing $DRUN_PROJECT_NAME"

# Run tests
npm test
```

### Directory Configuration

Per-directory settings:

```bash
# ~/projects/web-app/.drun
NODE_VERSION="18.0.0"
DEPLOY_BRANCH="main"
TEST_COMMAND="npm test"

# ~/projects/api/.drun  
PYTHON_VERSION="3.11"
DEPLOY_BRANCH="production"
TEST_COMMAND="pytest"
```

Auto-load on directory change:
```bash
# Add to shell RC
cd() {
    builtin cd "$@"
    if [[ -f ".drun" ]]; then
        source ".drun"
        echo "Loaded .drun configuration"
    fi
}
```

## Best Practices

### 1. Security First

```bash
# Good: Use environment variables
API_KEY="${API_KEY:?API_KEY not set}"

# Bad: Hardcode secrets
API_KEY="sk-1234567890abcdef"  # Never do this!

# Good: Check file permissions
if [[ -f "$DRUN_HOME/.env.secrets" ]]; then
    chmod 600 "$DRUN_HOME/.env.secrets"
fi
```

### 2. Validation

Always validate configuration:

```bash
# Validate required config
validate_config() {
    local errors=0
    
    # Check required files
    [[ -f "$DRUN_HOME/config" ]] || {
        echo "Warning: config file missing"
        ((errors++))
    }
    
    # Check required variables
    [[ -n "${API_BASE_URL:-}" ]] || {
        echo "Error: API_BASE_URL not set"
        ((errors++))
    }
    
    return $errors
}

# Run validation
if ! validate_config; then
    echo "Configuration errors detected"
    exit 1
fi
```

### 3. Documentation

Document all configuration:

```bash
# ~/.config/dotrun/env
# Global Environment Variables
# Last Updated: 2024-01-15

# API Configuration
# Required by: deploy/*, api/*
export API_BASE_URL="https://api.example.com"  # Production API
export API_TIMEOUT=30                          # Seconds

# Feature Flags
# Toggle features across all scripts  
export ENABLE_CACHE=true      # Enable Redis caching
export ENABLE_METRICS=false   # Disable metrics (development)
```

### 4. Defaults

Provide sensible defaults:

```bash
# Set defaults with parameter expansion
: "${LOG_LEVEL:=info}"
: "${TIMEOUT:=300}"
: "${RETRIES:=3}"

# Or with explicit defaults
LOG_LEVEL="${LOG_LEVEL:-info}"
TIMEOUT="${TIMEOUT:-300}"
RETRIES="${RETRIES:-3}"
```

### 5. Environment Separation

Separate environments clearly:

```bash
# Load environment-specific config
case "${ENVIRONMENT:-development}" in
    production)
        source "$DRUN_HOME/env.production"
        ;;
    staging)
        source "$DRUN_HOME/env.staging"
        ;;
    *)
        source "$DRUN_HOME/env.development"
        ;;
esac
```

## Next Steps

With configuration management mastered:

1. **Manage Aliases**: Set up [Alias Management](Alias-Management.md)
2. **Explore Examples**: See [Configuration Examples](Script-Examples.md#configuration)
3. **Team Setup**: Configure [Team Settings](Team-Workflows.md#team-standards)
4. **Secure Scripts**: Review [Security Best Practices](Script-Development.md#security-considerations)
5. **Troubleshoot**: Check [Configuration Issues](Troubleshooting.md#configuration)

---

[← Developer Experience](Developer-Experience.md) | [Alias Management →](Alias-Management.md) | [Top ↑](#configuration-management)
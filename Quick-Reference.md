# Quick Reference
**Essential DotRun commands and patterns at a glance**

## Core Commands

### Script Execution
```bash
drun script-name [args...]      # Run a script
drun category/script-name       # Run categorized script
drun collection/script-name     # Run script from collection
```

### Script Management
```bash
drun add script-name            # Create new script
drun add category/script-name   # Create script in category
drun edit script-name           # Edit existing script
drun edit:docs script-name      # Edit script documentation
drun move old-name new-name     # Move/rename script (preserves docs)
drun copy source target         # Copy script to new location
drun remove script-name         # Delete script (with confirmation)
```

### Information & Discovery
```bash
drun -l                         # List script names
drun -L                         # List scripts with descriptions
drun help script-name           # Show script help
drun docs script-name           # Show formatted documentation
drun which script-name          # Show script file path
```

## Collection Management

### Basic Collection Operations
```bash
drun import <repo-url> <name>   # Import collection from Git
drun collections list           # List all collections
drun collections info <name>    # Show collection details
drun collections update <name>  # Update specific collection
drun collections update-all     # Update all collections
drun collections remove <name>  # Remove collection
```

### Collection Examples
```bash
# Import from GitHub
drun import https://github.com/user/scripts.git team-tools

# Import from private repository
drun import git@github.com:company/tools.git company

# Import specific branch/tag
drun import -b development https://github.com/user/scripts.git dev-tools
```

## File Locations

### Directory Structure
```bash
~/.config/dotrun/
├── drun                        # Main executable
├── bin/                        # Personal scripts
│   ├── category1/
│   ├── category2/
│   └── script.sh
├── docs/                       # Script documentation
├── collections/                # Imported collections
├── helpers/                    # Utility libraries
└── drun_completion.*           # Shell completions
```

### Important Files
```bash
~/.config/dotrun/drun                    # Main DotRun executable
~/.local/bin/drun                        # Symlink to main executable
~/.config/dotrun/bin/script.sh           # Personal script
~/.config/dotrun/docs/script.md          # Script documentation
~/.config/dotrun/collections/name/       # Collection directory
```

## Script Template

### Basic Script Structure
```bash
#!/usr/bin/env bash
### DOC
# Brief description of what this script does
# Usage: drun script-name [options] [arguments]
# 
# Examples:
#   drun script-name
#   drun script-name --verbose file.txt
#
# Requirements: git, docker
### DOC
set -euo pipefail

main() {
    local arg1="${1:-default}"
    local flag_verbose=false
    
    # Parse arguments
    while [[ $# -gt 0 ]]; do
        case $1 in
            --verbose|-v)
                flag_verbose=true
                shift
                ;;
            --help|-h)
                show_help
                exit 0
                ;;
            *)
                # Handle positional arguments
                break
                ;;
        esac
    done
    
    # Script logic here
    echo "✅ Script completed successfully!"
}

show_help() {
    cat << EOF
Usage: drun script-name [options] [arguments]

Description goes here.

Options:
    -v, --verbose    Enable verbose output
    -h, --help       Show this help

Examples:
    drun script-name
    drun script-name --verbose file.txt
EOF
}

main "$@"
```

## Common Patterns

### Error Handling
```bash
# Exit on any error
set -euo pipefail

# Custom error function
error() {
    echo "❌ Error: $1" >&2
    [[ -n "${2:-}" ]] && echo "💡 Suggestion: $2" >&2
    exit 1
}

# Usage
[[ -f "$file" ]] || error "File not found: $file" "Check the file path"
```

### Dependency Checking
```bash
# Using DotRun helper
source "$DRUN_CONFIG/helpers/pkg.sh"
validatePkg git docker kubectl

# Manual checking
check_deps() {
    for cmd in git docker kubectl; do
        command -v "$cmd" >/dev/null || error "Missing dependency: $cmd"
    done
}
```

### Input Validation
```bash
# Required parameter
[[ -z "${1:-}" ]] && error "Usage: drun script-name <required-param>"

# File/directory existence
[[ -f "$config_file" ]] || error "Config file not found: $config_file"
[[ -d "$target_dir" ]] || error "Directory not found: $target_dir"

# Valid options
case "$environment" in
    staging|production) ;;
    *) error "Invalid environment: $environment" "Use 'staging' or 'production'" ;;
esac
```

### Progress Indicators
```bash
# Simple progress
echo "🚀 Starting deployment..."
echo "📦 Building application..."
echo "☁️  Uploading to cloud..."
echo "✅ Deployment complete!"

# Spinner (if installed)
if command -v spinner >/dev/null; then
    spinner "Building..." long_running_command
fi
```

## Environment Variables

### DotRun Variables
```bash
$DRUN_CONFIG                    # DotRun config directory (~/.config/dotrun)
$DRUN_VERSION                   # DotRun version
$EDITOR                         # Editor for script editing
```

### Common Environment Patterns
```bash
# Environment-specific behavior
ENVIRONMENT="${ENVIRONMENT:-development}"
case "$ENVIRONMENT" in
    production) set_production_settings ;;
    staging) set_staging_settings ;;
    *) set_development_settings ;;
esac

# Debug mode
DEBUG="${DEBUG:-false}"
[[ "$DEBUG" == "true" ]] && set -x
```

## Keyboard Shortcuts & Completion

### Tab Completion
```bash
drun <TAB>                      # List all available scripts
drun git/<TAB>                  # List scripts in git category
drun edit <TAB>                 # List scripts to edit
drun help <TAB>                 # List scripts with help
```

### Shell Integration
```bash
# Add to ~/.bashrc or ~/.zshrc
source ~/.config/dotrun/drun_completion.bash  # Bash
source ~/.config/dotrun/drun_completion.zsh   # Zsh

# Fish completion
cp ~/.config/dotrun/drun_completion.fish ~/.config/fish/completions/drun.fish
```

## Integration Examples

### Git Hooks
```bash
# .git/hooks/pre-commit
#!/usr/bin/env bash
drun validation/pre-commit-checks
```

### CI/CD Integration
```yaml
# GitHub Actions
- name: Setup DotRun
  run: curl -fsSL https://raw.githubusercontent.com/jvPalma/dotrun/master/install.sh | sh
- name: Run tests
  run: drun project/test-all
```

### Docker
```bash
# Mount DotRun in container
docker run -v ~/.config/dotrun:/dotrun:ro ubuntu /dotrun/bin/script.sh
```

### Cron Jobs
```bash
# Add to crontab
0 2 * * * /home/user/.local/bin/drun maintenance/daily-backup
```

## Troubleshooting Quick Fixes

### Common Issues
```bash
# Command not found
export PATH="$PATH:~/.local/bin"

# Permission denied
chmod +x ~/.config/dotrun/bin/script.sh

# Completion not working
source ~/.config/dotrun/drun_completion.bash

# Update DotRun
curl -fsSL https://raw.githubusercontent.com/jvPalma/dotrun/master/install.sh | sh
```

### Debug Mode
```bash
# Enable bash debugging
export DRUN_DEBUG=1
drun script-name

# Or in script
set -x  # Enable debugging
set +x  # Disable debugging
```

## Best Practices Checklist

### Script Creation
- [ ] Use descriptive, kebab-case names
- [ ] Include `### DOC` section with usage examples
- [ ] Add `set -euo pipefail` for error handling
- [ ] Check dependencies at script start
- [ ] Validate inputs and provide clear error messages
- [ ] Test script in clean environment before sharing

### Team Collaboration
- [ ] Use consistent naming conventions
- [ ] Document all scripts thoroughly
- [ ] Review scripts before adding to collections
- [ ] Version collections with semantic versioning
- [ ] Communicate changes to team members

### Security
- [ ] Never hardcode secrets or passwords
- [ ] Validate all user inputs
- [ ] Use secure temporary files (`mktemp`)
- [ ] Set appropriate file permissions
- [ ] Avoid dangerous operations without safeguards

---

## Need More Help?

- **Detailed Guides**: [Home](Home) • [Quick Start](Quick-Start-Tutorial) • [API Reference](API-Reference)
- **Examples**: [Script Examples](Script-Examples) • [Workflow Recipes](Workflow-Recipes)
- **Support**: [FAQ](FAQ) • [Troubleshooting](Troubleshooting) • [GitHub Issues](https://github.com/jvPalma/dotrun/issues)

---

*Keep this reference handy for quick lookups while working with DotRun!*
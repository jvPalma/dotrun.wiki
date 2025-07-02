# API Reference

Complete reference for all DotRun commands, options, and usage patterns. This page serves as the definitive command documentation.

## Command Syntax

```bash
drun [OPTIONS] [COMMAND] [ARGUMENTS...]
```

## Global Options

### `--help`, `-h`
Display help information.

```bash
drun --help                 # General help
drun script-name --help     # Script-specific help (if script supports it)
```

### `--version`, `-v`
Display DotRun version information.

```bash
drun --version
# Output: DotRun v2.0.0
```

### `--list`, `-l`
List available scripts (short format).

```bash
drun -l
# Output:
# git/branch-cleanup
# docker/cleanup
# utils/backup
```

### `--list-detailed`, `-L`
List available scripts with descriptions.

```bash
drun -L
# Output:
# git/branch-cleanup    - Clean up merged git branches
# docker/cleanup        - Remove unused Docker containers and images
# utils/backup          - Backup important files
```

## Script Management Commands

### `add <script-name>`
Create a new script with documentation template.

**Syntax:**
```bash
drun add <script-name>
drun add <category>/<script-name>
```

**Examples:**
```bash
drun add hello                    # Creates hello.sh
drun add git/branch-tool         # Creates git/branch-tool.sh
drun add deploy/staging          # Creates deploy/staging.sh
```

**What it does:**
- Creates executable script file in appropriate directory
- Generates documentation template
- Creates corresponding markdown documentation
- Opens script in your `$EDITOR`

### `edit <script-name>`
Edit an existing script.

**Syntax:**
```bash
drun edit <script-name>
```

**Examples:**
```bash
drun edit hello
drun edit git/branch-tool
drun edit deploy/staging
```

### `edit:docs <script-name>`
Edit the markdown documentation for a script.

**Syntax:**
```bash
drun edit:docs <script-name>
```

**Examples:**
```bash
drun edit:docs hello
drun edit:docs git/branch-tool
```

### `move <source> <destination>`
Move or rename a script with all documentation.

**Aliases:** `rename`, `mv`

**Syntax:**
```bash
drun move <source-script> <destination-script>
drun rename <source-script> <destination-script>
drun mv <source-script> <destination-script>
```

**Examples:**
```bash
# Simple rename
drun move oldname newname

# Move to category
drun move script git/script

# Rename and move
drun move old-script utils/new-script

# Reorganize categories
drun move git/old-tool docker/new-tool
```

**What it does:**
- Moves script file to new location
- Updates documentation path
- Preserves file permissions
- Updates internal references
- Creates directories as needed

### `remove <script-name>`, `rm <script-name>`
Remove a script and its documentation.

**Syntax:**
```bash
drun remove <script-name>
drun rm <script-name>
```

**Examples:**
```bash
drun remove old-script
drun rm git/unused-tool
```

**Safety:**
- Prompts for confirmation
- Removes both script and documentation
- Cannot be undone (unless using git)

## Documentation Commands

### `help <script-name>`
Display inline script documentation (from `### DOC` sections).

**Syntax:**
```bash
drun help <script-name>
```

**Examples:**
```bash
drun help git/branch-cleanup
# Shows usage, options, and examples from script comments
```

### `docs <script-name>`
Display full markdown documentation (if `glow` is installed).

**Syntax:**
```bash
drun docs <script-name>
```

**Examples:**
```bash
drun docs git/branch-cleanup
# Opens formatted markdown documentation
```

**Fallback:**
If `glow` is not installed, falls back to `cat` or `less`.

## Collection Management

### `import <repository-url> <collection-name>`
Import a script collection from a Git repository.

**Syntax:**
```bash
drun import <git-url> <collection-name>
drun import <local-path> <collection-name>
```

**Examples:**
```bash
# Import from GitHub
drun import https://github.com/team/scripts.git team-tools

# Import from SSH
drun import git@github.com:team/scripts.git team-tools

# Import from local directory
drun import /path/to/scripts local-tools
```

**What it does:**
- Clones repository to `~/.config/dotrun/collections/<collection-name>`
- Makes scripts available with `collection-name/script-name` syntax
- Maintains separate git history

### `export <source-path> <destination-path> [--git]`
Export scripts to create a shareable collection.

**Syntax:**
```bash
drun export <source> <destination> [--git]
```

**Examples:**
```bash
# Export personal scripts
drun export ~/.config/dotrun/bin ./my-scripts

# Export with git initialization
drun export ~/.config/dotrun/bin ./my-scripts --git

# Export specific category
drun export ~/.config/dotrun/bin/git ./git-tools
```

**Options:**
- `--git`: Initialize as git repository

### `collections list`
List all imported collections.

**Syntax:**
```bash
drun collections list
drun collections ls
```

**Output:**
```
Collection Name    Repository                              Last Updated
team-tools        git@github.com:team/scripts.git        2024-01-15
personal-extras   https://github.com/user/extras.git     2024-01-10
```

### `collections update <collection-name>`
Update a collection from its remote repository.

**Syntax:**
```bash
drun collections update <collection-name>
drun collections update all
```

**Examples:**
```bash
# Update specific collection
drun collections update team-tools

# Update all collections
drun collections update all
```

### `collections remove <collection-name>`
Remove an imported collection.

**Syntax:**
```bash
drun collections remove <collection-name>
drun collections rm <collection-name>
```

**Examples:**
```bash
drun collections remove old-collection
```

**Safety:**
- Prompts for confirmation
- Completely removes collection directory

## Script Execution

### `<script-name> [arguments...]`
Execute a script with optional arguments.

**Syntax:**
```bash
drun <script-name> [args...]
drun <collection>/<script-name> [args...]
```

**Examples:**
```bash
# Run personal script
drun git/branch-cleanup

# Run collection script
drun team-tools/deploy staging

# Pass arguments
drun utils/backup ~/Documents /backup/location

# Run with environment variables
ENV_VAR=value drun script-name
```

## Environment Variables

### `DRUN_CONFIG`
Path to DotRun configuration directory.

**Default:** `~/.config/dotrun`

**Usage:**
```bash
export DRUN_CONFIG="/custom/path"
```

### `EDITOR`
Preferred text editor for script editing.

**Default:** `vi` or system default

**Usage:**
```bash
export EDITOR="code"      # VS Code
export EDITOR="vim"       # Vim
export EDITOR="nano"      # Nano
```

### `DRUN_DEBUG`
Enable debug output.

**Usage:**
```bash
export DRUN_DEBUG=1
drun script-name          # Shows debug output
```

## Configuration Files

### `.drun-config`
Global configuration file (optional).

**Location:** `~/.config/dotrun/.drun-config`

**Format:**
```bash
# Default editor
EDITOR=code

# Custom settings
DEFAULT_TEMPLATE=advanced
AUTO_LINT=true
```

### `.drun-collection.yml`
Collection metadata file.

**Location:** `collection-root/.drun-collection.yml`

**Format:**
```yaml
name: "collection-name"
description: "Collection description"
author: "Author Name"
version: "1.0.0"
dependencies:
  - git
  - docker
  - kubectl
optional_dependencies:
  - glow
  - jq
categories:
  - deployment
  - git
  - docker
```

## Exit Codes

DotRun uses standard Unix exit codes:

| Code | Meaning |
|------|---------|
| 0    | Success |
| 1    | General error |
| 2    | Misuse of shell command |
| 126  | Script not executable |
| 127  | Script not found |
| 128+ | Fatal error signal |

## Script Requirements

### File Structure
```bash
#!/usr/bin/env bash
### DOC
# Script description
# Usage: drun script-name [options]
### DOC
set -euo pipefail

main() {
    # Script logic here
    echo "Script executed successfully"
}

main "$@"
```

### Required Elements

1. **Shebang Line**: `#!/usr/bin/env bash`
2. **DOC Sections**: Inline documentation between `### DOC` markers
3. **Error Handling**: `set -euo pipefail` recommended
4. **Main Function**: Entry point function called with `"$@"`

### Optional Elements

1. **Argument Parsing**: Handle command-line options
2. **Help Function**: Built-in help with `--help` flag
3. **Dependencies**: Check for required tools
4. **Configuration**: Load settings from environment or files

## Advanced Usage Patterns

### Argument Parsing Template
```bash
usage() {
    cat << EOF
Usage: drun script-name [OPTIONS] [ARGUMENTS]

OPTIONS:
    -h, --help      Show this help
    -v, --verbose   Enable verbose output
    --option VALUE  Specify option value

EXAMPLES:
    drun script-name
    drun script-name --verbose
    drun script-name --option value
EOF
}

parse_args() {
    while [[ $# -gt 0 ]]; do
        case $1 in
            -h|--help)
                usage
                exit 0
                ;;
            -v|--verbose)
                VERBOSE=true
                shift
                ;;
            --option)
                OPTION_VALUE="$2"
                shift 2
                ;;
            *)
                echo "Unknown option: $1"
                usage
                exit 1
                ;;
        esac
    done
}
```

### Error Handling
```bash
# Strict error handling
set -euo pipefail

# Custom error function
error() {
    echo "❌ Error: $1" >&2
    exit 1
}

# Usage
command || error "Command failed"
[[ -f "$file" ]] || error "File not found: $file"
```

### Dependency Checking
```bash
# Using DotRun helpers
source "$DRUN_CONFIG/helpers/pkg.sh"
validatePkg git docker kubectl

# Manual checking
check_dependencies() {
    local deps=("git" "docker" "kubectl")
    for dep in "${deps[@]}"; do
        if ! command -v "$dep" >/dev/null 2>&1; then
            error "Required dependency not found: $dep"
        fi
    done
}
```

## Integration Patterns

### Git Workflow Scripts
```bash
# Access git helpers
source "$DRUN_CONFIG/helpers/git.sh"

# Common patterns
cd_repo_root                    # Change to git root
current_branch=$(git_current_branch)
default_branch=$(git_default_branch)
```

### Docker Scripts
```bash
# Container management
docker_running() {
    docker ps --format "table {{.Names}}\t{{.Status}}" | grep -v NAMES
}

docker_cleanup() {
    docker container prune -f
    docker image prune -f
}
```

### Configuration Management
```bash
# Load configuration
load_config() {
    local config_file="$HOME/.config/dotrun/.drun-config"
    [[ -f "$config_file" ]] && source "$config_file"
}

# Environment-specific settings
case "${ENVIRONMENT:-development}" in
    production)
        API_URL="https://api.prod.com"
        ;;
    staging)
        API_URL="https://api.staging.com"
        ;;
    *)
        API_URL="https://api.dev.com"
        ;;
esac
```

## Troubleshooting Commands

### Debug Script Execution
```bash
# Run with debug output
bash -x ~/.local/bin/drun script-name

# Check script syntax
bash -n ~/.config/dotrun/bin/script-name.sh

# Verbose DotRun execution
DRUN_DEBUG=1 drun script-name
```

### Verify Installation
```bash
# Check DotRun installation
which drun
drun --version

# Check directory structure
ls -la ~/.config/dotrun/

# Test basic functionality
drun -l
```

### Collection Debugging
```bash
# List collection details
drun collections list --verbose

# Check collection structure
ls -la ~/.config/dotrun/collections/collection-name/

# Verify collection scripts
find ~/.config/dotrun/collections -name "*.sh" -exec bash -n {} \;
```

---

**Quick Reference Card:**

| Command | Description |
|---------|-------------|
| `drun -l` | List all scripts |
| `drun -L` | List scripts with descriptions |
| `drun add name` | Create new script |
| `drun edit name` | Edit script |
| `drun move old new` | Move/rename script |
| `drun help name` | Show script help |
| `drun docs name` | Show full documentation |
| `drun import url name` | Import collection |
| `drun collections list` | List collections |
| `drun script-name` | Run script |

For more examples and use cases, see the [Quick Start Tutorial](Quick-Start-Tutorial) and [Workflow Recipes](Workflow-Recipes).
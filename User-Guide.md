# User Guide

[← Installation Guide](Installation-Guide.md) | [Home](Home.md) | [Script Development →](Script-Development.md)

---

## Table of Contents
- [Quick Start Tutorial](#quick-start-tutorial)
- [Core Commands](#core-commands)
- [Script Management](#script-management)
- [Documentation Features](#documentation-features)
- [Working with Categories](#working-with-categories)
- [Best Practices](#best-practices)
- [Advanced Usage](#advanced-usage)
- [Next Steps](#next-steps)

## Quick Start Tutorial

Let's create and use your first DotRun script:

### 1. Create a Simple Script

```bash
# Create a new script called 'hello'
drun add hello

# This opens your editor with a template. Add this content:
#!/usr/bin/env bash
### DOC
# Hello World Script
#
# A simple demonstration script for DotRun
#
# Usage: drun hello [name]
#
# Arguments:
#   name - Optional name to greet (default: World)
#
# Examples:
#   drun hello          # Outputs: Hello, World!
#   drun hello Alice    # Outputs: Hello, Alice!
### DOC

name="${1:-World}"
echo "Hello, $name!"
```

### 2. Run Your Script

```bash
# Run with default
drun hello
# Output: Hello, World!

# Run with argument
drun hello DotRun
# Output: Hello, DotRun!
```

### 3. View Documentation

```bash
# View the inline documentation
drun help hello

# If you have glow installed, it renders as formatted markdown
```

## Core Commands

### Script Execution
```bash
drun <script>           # Run a script
drun <script> [args]    # Run with arguments
drun <category>/<script> # Run categorized script
```

### Script Management
```bash
drun add <name>         # Create new script
drun edit <name>        # Edit existing script
drun rm <name>          # Remove script
drun mv <old> <new>     # Move/rename script
drun cp <source> <dest> # Copy script
```

### Discovery & Help
```bash
drun -l, --list         # List all scripts
drun -L, --list-verbose # List with descriptions
drun help <script>      # Show script documentation
drun --version          # Show version
drun --info             # Show installation info
```

## Script Management

### Creating Scripts

When you create a script with `drun add`, you get:
- Executable permissions set automatically
- Documentation template included
- ShellCheck linting (if installed)
- Git tracking (automatic commit)

```bash
# Create in a category
drun add git/cleanup

# Create with custom template
drun add deploy/prod --template=deploy
```

### Organizing with Categories

Categories help organize related scripts:

```bash
# Create categorized scripts
drun add git/branch-cleanup
drun add docker/cleanup
drun add deploy/staging

# List scripts by category
drun -l git/     # List only git scripts
drun -L docker/  # Verbose list of docker scripts
```

### Moving and Copying

```bash
# Move to a category
drun mv cleanup git/cleanup

# Rename within category
drun mv git/cleanup git/branch-cleanup

# Copy for modification
drun cp deploy/staging deploy/production
```

## Documentation Features

### Inline Documentation

Every script should include a `### DOC` section:

```bash
#!/usr/bin/env bash
### DOC
# Script Name
#
# Brief description of what this script does
#
# Usage: drun scriptname [options]
#
# Options:
#   -h, --help    Show this help message
#   -v, --verbose Enable verbose output
#
# Examples:
#   drun scriptname
#   drun scriptname --verbose
#
# Dependencies:
#   - tool1: Description
#   - tool2: Description
### DOC

# Script implementation here
```

### Markdown Documentation

Create comprehensive guides in `docs/`:

```bash
# Create documentation
drun doc create git-workflows

# View documentation
drun doc view git-workflows

# List all documentation
drun doc list
```

## Working with Categories

### Standard Categories

Organize scripts by purpose:

- `git/` - Git workflows and utilities
- `docker/` - Container management
- `deploy/` - Deployment scripts
- `test/` - Testing utilities
- `setup/` - Environment setup
- `utils/` - General utilities

### Category Best Practices

1. **Consistent Naming**: Use lowercase, hyphen-separated names
2. **Clear Purpose**: Each category should have a clear theme
3. **Documentation**: Include a README in each category
4. **Shared Functions**: Use `_lib.sh` for shared code

Example structure:
```
~/.config/dotrun/bin/
├── git/
│   ├── _lib.sh          # Shared git functions
│   ├── branch-cleanup
│   ├── quick-commit
│   └── README.md
├── deploy/
│   ├── staging
│   ├── production
│   └── rollback
└── utils/
    ├── backup
    └── clean-logs
```

## Best Practices

### 1. Documentation First
- Always include `### DOC` sections
- Document parameters and examples
- Keep documentation up-to-date

### 2. Error Handling
```bash
set -euo pipefail  # Exit on error, undefined vars, pipe failures
```

### 3. Consistent Style
- Use ShellCheck for linting
- Follow naming conventions
- Include progress messages

### 4. Version Control
```bash
# Commit changes regularly
cd ~/.config/dotrun
git add -A
git commit -m "Add deployment scripts"
```

## Advanced Usage

### Script Arguments

Access arguments in your scripts:

```bash
#!/usr/bin/env bash
# All arguments
echo "All args: $@"

# Individual arguments
first_arg="$1"
second_arg="${2:-default}"

# Number of arguments
if [ $# -eq 0 ]; then
    echo "No arguments provided"
fi
```

### Environment Variables

DotRun provides these variables to scripts:

```bash
DRUN_HOME       # DotRun workspace directory
DRUN_BIN        # Scripts directory
DRUN_DOCS       # Documentation directory
DRUN_SCRIPT     # Current script name
DRUN_CATEGORY   # Current script category (if any)
```

### Shared Libraries

Create reusable functions:

```bash
# In git/_lib.sh
git_current_branch() {
    git rev-parse --abbrev-ref HEAD
}

# In git/push-upstream
source "$(dirname "$0")/_lib.sh"
branch=$(git_current_branch)
git push -u origin "$branch"
```

### Collections

Share script sets with your team:

```bash
# Export a collection
drun collection export git-tools ~/git-tools.tar.gz

# Import a collection
drun collection import ~/git-tools.tar.gz

# List collections
drun collection list
```

## Next Steps

Now that you understand the basics:

1. **Develop Scripts**: Learn [Script Development](Script-Development.md) best practices
2. **Team Collaboration**: Set up [Team Workflows](Team-Workflows.md)
3. **Configure Environment**: Explore [Configuration Management](Configuration-Management.md)
4. **Manage Aliases**: Use the [Alias System](Alias-Management.md)
5. **Browse Examples**: Check [Example Scripts](Script-Examples.md)

---

[← Installation Guide](Installation-Guide.md) | [Script Development →](Script-Development.md) | [Top ↑](#user-guide)
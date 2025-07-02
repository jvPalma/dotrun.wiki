# Developer Experience

[← Team Workflows](Team-Workflows.md) | [Home](Home.md) | [Configuration Management →](Configuration-Management.md)

---

## Table of Contents
- [Overview](#overview)
- [Shell Completions](#shell-completions)
- [Editor Integration](#editor-integration)
- [Automatic Linting](#automatic-linting)
- [Smart Aliases](#smart-aliases)
- [Productivity Features](#productivity-features)
- [Customization](#customization)
- [Next Steps](#next-steps)

## Overview

DotRun is designed with developer experience in mind:

- **Shell Completions**: Tab completion for all commands
- **Editor Support**: Integration with popular editors
- **Automatic Validation**: ShellCheck linting on save
- **Smart Features**: Aliases, shortcuts, and productivity tools
- **Customizable**: Adapt to your workflow

## Shell Completions

### Bash Completion

Enable tab completion in Bash:

```bash
# Add to ~/.bashrc
source ~/.config/dotrun/completions/drun-completion.bash

# Features:
# - Script name completion
# - Category completion
# - Option completion
# - Subcommand completion
```

Usage examples:
```bash
drun <TAB>                 # List all scripts
drun git/<TAB>             # List scripts in git category
drun deploy/prod<TAB>      # Complete to deploy/production
drun --<TAB>               # List all options
```

### Zsh Completion

Enhanced completion for Zsh:

```bash
# Add to ~/.zshrc
fpath=(~/.config/dotrun/completions $fpath)
autoload -U compinit && compinit

# Advanced features:
# - Fuzzy matching
# - Description display
# - Smart case matching
```

Zsh-specific features:
```bash
drun dep<TAB>              # Fuzzy matches deploy/
drun g/c<TAB>              # Matches git/cleanup
drun <TAB><TAB>            # Show descriptions
```

### Fish Completion

Fish shell automatic completion:

```bash
# Completions auto-loaded from:
# ~/.config/fish/completions/drun.fish

# Features:
# - Real-time suggestions
# - Syntax highlighting
# - Description preview
```

Fish usage:
```bash
drun <TAB>                 # Visual completion menu
drun --help<TAB>           # Shows option description
drun deploy/<TAB>          # Category-aware completion
```

### Custom Completions

Add custom completion logic:

```bash
# In completion file
_drun_custom_complete() {
    local cur="${COMP_WORDS[COMP_CWORD]}"
    
    # Add dynamic completions
    if [[ "$cur" == "project:"* ]]; then
        COMPREPLY=($(compgen -W "$(ls ~/projects)" -- "${cur#project:}"))
    fi
}
```

## Editor Integration

### VS Code

Create VS Code tasks:

```json
// .vscode/tasks.json
{
    "version": "2.0.0",
    "tasks": [
        {
            "label": "DotRun: List Scripts",
            "type": "shell",
            "command": "drun -L",
            "problemMatcher": []
        },
        {
            "label": "DotRun: Run Script",
            "type": "shell",
            "command": "drun ${input:scriptName}",
            "problemMatcher": []
        }
    ],
    "inputs": [
        {
            "id": "scriptName",
            "type": "promptString",
            "description": "Script name to run"
        }
    ]
}
```

VS Code snippets:
```json
// snippets/dotrun.json
{
    "DotRun Script": {
        "prefix": "drun-script",
        "body": [
            "#!/usr/bin/env bash",
            "### DOC",
            "# ${1:Script Name} - ${2:Brief description}",
            "#",
            "# ${3:Detailed description}",
            "#",
            "# Usage: drun ${TM_FILENAME_BASE} ${4:[options]}",
            "#",
            "# Examples:",
            "#   drun ${TM_FILENAME_BASE}",
            "### DOC",
            "",
            "set -euo pipefail",
            "",
            "$0"
        ]
    }
}
```

### Vim/Neovim

Vim integration:

```vim
" ~/.vimrc or ~/.config/nvim/init.vim

" Run current script with DotRun
nnoremap <leader>dr :!drun %:t:r<CR>

" Edit DotRun script
command! -nargs=1 DRunEdit :e ~/.config/dotrun/bin/<args>

" List DotRun scripts
command! DRunList :!drun -L

" Create new script
function! DRunNew(name)
    execute '!drun add ' . a:name
    execute 'e ~/.config/dotrun/bin/' . a:name
endfunction
command! -nargs=1 DRunNew :call DRunNew(<q-args>)
```

### Emacs

Emacs configuration:

```elisp
;; ~/.emacs.d/init.el

;; DotRun mode
(defun drun-run-script ()
  "Run current script with DotRun"
  (interactive)
  (shell-command 
    (concat "drun " (file-name-base (buffer-file-name)))))

(defun drun-list-scripts ()
  "List all DotRun scripts"
  (interactive)
  (shell-command "drun -L"))

;; Keybindings
(global-set-key (kbd "C-c d r") 'drun-run-script)
(global-set-key (kbd "C-c d l") 'drun-list-scripts)
```

## Automatic Linting

### ShellCheck Integration

DotRun automatically runs ShellCheck:

```bash
# Automatic linting on:
drun add newscript         # After creation
drun edit existingscript   # After editing
drun lint                  # Manual lint all scripts
```

Configure linting:

```bash
# Disable linting
export DRUN_NO_LINT=1

# Custom ShellCheck options
export SHELLCHECK_OPTS="-e SC2034 -e SC2154"

# Lint specific severity
export DRUN_LINT_LEVEL="error"  # error, warning, info, style
```

### Custom Linters

Add custom validation:

```bash
# ~/.config/dotrun/hooks/pre-save
#!/usr/bin/env bash

# Check for common issues
check_script() {
    local script="$1"
    
    # Must have documentation
    if ! grep -q "^### DOC" "$script"; then
        echo "Error: Missing ### DOC section"
        return 1
    fi
    
    # Check for hardcoded paths
    if grep -q "/home/$(whoami)" "$script"; then
        echo "Warning: Hardcoded home path detected"
    fi
    
    # Verify shebang
    if ! head -1 "$script" | grep -q "^#!/usr/bin/env"; then
        echo "Warning: Use #!/usr/bin/env for portability"
    fi
}

check_script "$1"
```

## Smart Aliases

### Alias Management

DotRun includes alias management:

```bash
# Add alias
drun alias add gc "git commit -m"

# List aliases
drun alias list

# Remove alias
drun alias rm gc

# Export aliases
drun alias export > ~/.aliases
```

### Category-based Aliases

Organize aliases by category:

```bash
# Git aliases
drun alias add git/st "git status"
drun alias add git/co "git checkout"
drun alias add git/cm "git commit -m"

# Docker aliases
drun alias add docker/ps "docker ps --format 'table {{.Names}}\t{{.Status}}'"
drun alias add docker/clean "docker system prune -af"

# List by category
drun alias list git/
```

### Smart Alias Features

Advanced alias capabilities:

```bash
# Aliases with functions
drun alias add mkcd 'f() { mkdir -p "$1" && cd "$1"; }; f'

# Aliases with completion
drun alias add proj 'cd ~/projects/$1' --complete-dirs

# Conditional aliases
drun alias add update 'if [[ "$OSTYPE" == "darwin"* ]]; then brew update; else sudo apt update; fi'
```

## Productivity Features

### Quick Commands

Built-in productivity commands:

```bash
# Quick navigation
drun cd git          # cd ~/.config/dotrun/bin/git
drun cd docs         # cd ~/.config/dotrun/docs

# Quick creation
drun quick deploy-fix  # Create and edit immediately

# Batch operations
drun lint --all        # Lint all scripts
drun test --all        # Run all test scripts
```

### Script Templates

Use templates for common patterns:

```bash
# List templates
drun template list

# Create from template
drun add api/newservice --template=rest-api

# Create custom template
drun template create mytemplate

# Share templates
drun template export mytemplate > mytemplate.sh
```

### Workflow Automation

Automate common workflows:

```bash
# Git workflow
drun workflow git-feature "feature-name"
# Creates branch, sets up PR template, etc.

# Release workflow  
drun workflow release "1.2.3"
# Tags, builds, deploys, notifies

# Daily workflow
drun workflow daily
# Updates repos, cleans temp files, backs up
```

### Integration Hooks

Hook into DotRun events:

```bash
# ~/.config/dotrun/hooks/post-add
#!/usr/bin/env bash
# Run after adding new script

script="$1"
echo "New script created: $script"

# Auto-commit
cd ~/.config/dotrun
git add "bin/$script"
git commit -m "Add: $script"

# Notify team
slack-notify "#dev-scripts" "New script added: $script"
```

## Customization

### Configuration File

Create a DotRun configuration:

```bash
# ~/.config/dotrun/config
DRUN_DEFAULT_EDITOR="code"
DRUN_DEFAULT_SHELL="bash"
DRUN_COMPLETION_STYLE="verbose"
DRUN_LINT_ON_SAVE=true
DRUN_AUTO_COMMIT=true
DRUN_TEMPLATE_DIR="$HOME/.config/dotrun/my-templates"
```

### Custom Commands

Add custom subcommands:

```bash
# ~/.config/dotrun/commands/stats
#!/usr/bin/env bash
# Show script statistics

echo "DotRun Statistics:"
echo "=================="
echo "Total scripts: $(find ~/.config/dotrun/bin -type f | wc -l)"
echo "Categories: $(find ~/.config/dotrun/bin -type d -mindepth 1 | wc -l)"
echo "Documentation: $(find ~/.config/dotrun/docs -name "*.md" | wc -l)"

# Make executable
chmod +x ~/.config/dotrun/commands/stats

# Use: drun stats
```

### Themes and Colors

Customize output colors:

```bash
# ~/.config/dotrun/theme
DRUN_COLOR_SUCCESS="32"     # Green
DRUN_COLOR_ERROR="31"       # Red  
DRUN_COLOR_WARNING="33"     # Yellow
DRUN_COLOR_INFO="34"        # Blue
DRUN_COLOR_HEADER="35"      # Magenta
DRUN_COLOR_CATEGORY="36"    # Cyan

# Unicode symbols
DRUN_SYMBOL_SUCCESS="✓"
DRUN_SYMBOL_ERROR="✗"
DRUN_SYMBOL_WARNING="⚠"
DRUN_SYMBOL_INFO="ℹ"
```

### Plugins

Create DotRun plugins:

```bash
# ~/.config/dotrun/plugins/git-integration.sh

# Auto-detect git repos
drun_git_detect() {
    if [[ -d .git ]]; then
        export DRUN_GIT_REPO=$(basename "$PWD")
        export DRUN_GIT_BRANCH=$(git branch --show-current)
    fi
}

# Add to prompt
PROMPT_COMMAND="drun_git_detect; $PROMPT_COMMAND"

# Context-aware scripts
drun() {
    if [[ -n "$DRUN_GIT_REPO" && "$1" == "commit" ]]; then
        command drun git/quick-commit "${@:2}"
    else
        command drun "$@"
    fi
}
```

## Next Steps

Enhance your DotRun experience:

1. **Configure Environment**: Set up [Configuration Management](Configuration-Management.md)
2. **Manage Aliases**: Learn [Alias Management](Alias-Management.md)
3. **Team Setup**: Configure [Team Collaboration](Team-Collaboration.md)
4. **Browse Examples**: See [Example Scripts](Script-Examples.md)
5. **Troubleshooting**: Check [Troubleshooting Guide](Troubleshooting.md)

---

[← Team Collaboration](Team-Collaboration.md) | [Configuration Management →](Configuration-Management.md) | [Top ↑](#developer-experience)
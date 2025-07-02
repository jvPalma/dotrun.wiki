# Alias Management

[← Configuration Management](Configuration-Management.md) | [Home](Home.md) | [Developer Experience →](Developer-Experience.md)

---

## Table of Contents
- [Overview](#overview)
- [Creating Aliases](#creating-aliases)
- [Managing Aliases](#managing-aliases)
- [Category-based Aliases](#category-based-aliases)
- [Shell Integration](#shell-integration)
- [Import and Export](#import-and-export)
- [Best Practices](#best-practices)
- [Next Steps](#next-steps)

## Overview

DotRun's alias management system provides:

- **Unified Management**: Manage aliases across bash, zsh, and fish
- **Category Organization**: Group related aliases
- **Easy Sharing**: Export and import alias collections
- **Shell Agnostic**: Works with your preferred shell
- **Git Integration**: Version control your aliases

## Creating Aliases

### Basic Alias Creation

```bash
# Add simple alias
drun alias add ll "ls -la"

# Add with description
drun alias add gst "git status" --desc "Quick git status"

# Add complex alias
drun alias add mkcd 'f() { mkdir -p "$1" && cd "$1"; }; f'
```

### Alias with Arguments

```bash
# Function-based alias
drun alias add extract 'f() {
    case $1 in
        *.tar.gz) tar -xzf "$1" ;;
        *.tar.bz2) tar -xjf "$1" ;;
        *.zip) unzip "$1" ;;
        *) echo "Unknown archive type" ;;
    esac
}; f'

# Conditional alias
drun alias add update 'if [[ "$OSTYPE" == "darwin"* ]]; then
    brew update && brew upgrade
else
    sudo apt update && sudo apt upgrade
fi'
```

### Platform-specific Aliases

```bash
# macOS specific
drun alias add --platform darwin showfiles "defaults write com.apple.finder AppleShowAllFiles TRUE"

# Linux specific
drun alias add --platform linux pbcopy "xclip -selection clipboard"

# WSL specific
drun alias add --platform wsl explorer "explorer.exe ."
```

## Managing Aliases

### Listing Aliases

```bash
# List all aliases
drun alias list

# List with descriptions
drun alias list --verbose

# List by category
drun alias list git/

# Search aliases
drun alias search commit
```

### Editing Aliases

```bash
# Edit existing alias
drun alias edit ll

# Update alias command
drun alias update ll "ls -lah --color=auto"

# Add description to existing alias
drun alias desc gst "Show git repository status"
```

### Removing Aliases

```bash
# Remove single alias
drun alias rm oldAlias

# Remove by category
drun alias rm git/  # Removes all git aliases

# Remove with confirmation
drun alias rm --confirm important-alias
```

## Category-based Aliases

### Creating Categories

Organize aliases by purpose:

```bash
# Git aliases
drun alias add git/s "git status"
drun alias add git/c "git commit -m"
drun alias add git/p "git push"
drun alias add git/pl "git pull"
drun alias add git/co "git checkout"
drun alias add git/br "git branch"

# Docker aliases
drun alias add docker/ps "docker ps --format 'table {{.Names}}\t{{.Status}}'"
drun alias add docker/stop "docker stop $(docker ps -q)"
drun alias add docker/clean "docker system prune -af"

# Navigation aliases
drun alias add nav/projects "cd ~/projects"
drun alias add nav/downloads "cd ~/Downloads"
drun alias add nav/.. "cd .."
drun alias add nav/... "cd ../.."
```

### Category Management

```bash
# List categories
drun alias categories

# Show category details
drun alias info git/

# Rename category
drun alias mv git/ version-control/

# Export category
drun alias export git/ > git-aliases.sh
```

## Shell Integration

### Bash Integration

```bash
# ~/.bashrc
source ~/.config/dotrun/aliases/bash_aliases

# Enable on-demand loading
if command -v drun &> /dev/null; then
    eval "$(drun alias init bash)"
fi
```

### Zsh Integration

```bash
# ~/.zshrc
source ~/.config/dotrun/aliases/zsh_aliases

# With oh-my-zsh
plugins=(... dotrun-aliases)

# Enable on-demand loading
if command -v drun &> /dev/null; then
    eval "$(drun alias init zsh)"
fi
```

### Fish Integration

```fish
# ~/.config/fish/config.fish
source ~/.config/dotrun/aliases/fish_aliases

# Enable on-demand loading
if command -v drun > /dev/null
    drun alias init fish | source
end
```

### Universal Shell Support

DotRun automatically detects your shell:

```bash
# Auto-detect and configure
drun alias configure

# Force specific shell
drun alias configure --shell bash
```

## Import and Export

### Exporting Aliases

```bash
# Export all aliases
drun alias export > my-aliases.sh

# Export specific category
drun alias export git/ > git-aliases.sh

# Export in different formats
drun alias export --format json > aliases.json
drun alias export --format yaml > aliases.yaml

# Export for specific shell
drun alias export --shell fish > aliases.fish
```

### Importing Aliases

```bash
# Import from file
drun alias import aliases.sh

# Import with prefix (avoid conflicts)
drun alias import team-aliases.sh --prefix team-

# Import specific aliases
drun alias import aliases.sh --only "git/*,docker/*"

# Dry run (preview)
drun alias import new-aliases.sh --dry-run
```

### Sharing Aliases

Create shareable alias collections:

```bash
# Create collection
cat > team-aliases.drun << 'EOF'
# Team Aliases Collection
# Version: 1.0
# Description: Standard team development aliases

[git]
s = git status
c = git commit -m
p = git push
pl = git pull

[docker]
up = docker-compose up -d
down = docker-compose down
logs = docker-compose logs -f

[npm]
ni = npm install
nr = npm run
nt = npm test
EOF

# Import collection
drun alias import team-aliases.drun
```

## Best Practices

### 1. Naming Conventions

Use consistent, memorable names:

```bash
# Good: Clear and consistent
drun alias add g "git"
drun alias add ga "git add"
drun alias add gc "git commit"
drun alias add gp "git push"

# Bad: Unclear abbreviations
drun alias add x "git"
drun alias add xa "git add"
```

### 2. Documentation

Always add descriptions:

```bash
# Add description with alias
drun alias add deploy-prod \
    "ssh prod-server 'cd /app && ./deploy.sh'" \
    --desc "Deploy to production server"

# Document complex aliases
drun alias add backup --desc "Backup important directories" << 'EOF'
tar -czf ~/backups/backup-$(date +%Y%m%d).tar.gz \
    ~/Documents \
    ~/Pictures \
    ~/projects \
    --exclude='*.tmp' \
    --exclude='node_modules'
EOF
```

### 3. Avoid Conflicts

Check for existing commands:

```bash
# Check before creating
command -v ll &> /dev/null && echo "ll already exists"

# Use prefixes for safety
drun alias add my-ll "ls -la"  # Instead of ll
```

### 4. Organize by Function

Group related aliases:

```bash
# Development workflow
drun alias add dev/start "npm run dev"
drun alias add dev/test "npm test"
drun alias add dev/build "npm run build"
drun alias add dev/deploy "npm run deploy"

# System maintenance
drun alias add sys/update "sudo apt update && sudo apt upgrade"
drun alias add sys/clean "sudo apt autoremove && sudo apt autoclean"
drun alias add sys/space "df -h | grep -E '^/dev/'"
```

### 5. Version Control

Track alias changes:

```bash
cd ~/.config/dotrun
git add aliases/
git commit -m "Add development workflow aliases"
```

### 6. Performance Considerations

For many aliases, use lazy loading:

```bash
# Instead of loading all aliases at shell start
# Load only when needed
alias drun-load-git='source ~/.config/dotrun/aliases/git_aliases'
alias drun-load-docker='source ~/.config/dotrun/aliases/docker_aliases'
```

## Advanced Features

### Dynamic Aliases

Create context-aware aliases:

```bash
# Project-specific aliases
drun alias add proj 'f() {
    case "$PWD" in
        */frontend*) npm run dev ;;
        */backend*) python manage.py runserver ;;
        *) echo "Not in a project directory" ;;
    esac
}; f'

# Git branch aware
drun alias add push 'f() {
    branch=$(git branch --show-current)
    if [[ "$branch" == "main" ]]; then
        echo "Are you sure you want to push to main?"
        read -r confirm
        [[ "$confirm" == "y" ]] && git push
    else
        git push
    fi
}; f'
```

### Alias Templates

Create reusable templates:

```bash
# Template for SSH aliases
drun alias template create ssh-server << 'EOF'
ssh -i ~/.ssh/{{KEY}} {{USER}}@{{HOST}} -p {{PORT:-22}}
EOF

# Use template
drun alias add prod-ssh --template ssh-server \
    KEY=prod-key \
    USER=deploy \
    HOST=prod.example.com
```

### Conditional Loading

Load aliases based on conditions:

```bash
# In shell RC file
# Load work aliases only on work machine
if [[ "$HOSTNAME" == "work-laptop" ]]; then
    drun alias load work/
fi

# Load project aliases when in project
if [[ -f .dotrun-aliases ]]; then
    source .dotrun-aliases
fi
```

## Troubleshooting

### Aliases Not Working

```bash
# Verify alias exists
drun alias list | grep myalias

# Check shell integration
drun alias doctor

# Reload aliases
drun alias reload
```

### Conflicts with Existing Commands

```bash
# Find conflicts
drun alias conflicts

# Force override (careful!)
drun alias add --force ll "ls -la"
```

### Performance Issues

```bash
# Profile alias loading time
time source ~/.config/dotrun/aliases/all_aliases

# Use lazy loading
drun alias configure --lazy
```

## Next Steps

With alias management mastered:

1. **Integrate Dotfiles**: Set up [Dotfile Integration](Dotfile-Integration.md)
2. **Share with Team**: Use [Team Workflows](Team-Workflows.md#alias-sharing)
3. **Browse Examples**: See [Alias Examples](Script-Examples.md#alias-examples)
4. **Optimize Shell**: Read [Developer Experience](Developer-Experience.md)
5. **Troubleshoot**: Check [Alias Issues](Troubleshooting.md#alias-problems)

---

[← Configuration Management](Configuration-Management.md) | [Dotfile Integration →](Dotfile-Integration.md) | [Top ↑](#alias-management)
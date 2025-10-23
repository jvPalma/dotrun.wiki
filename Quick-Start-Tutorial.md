# Quick Start Tutorial
**Skill Level: Beginner** • **Time: 10 minutes**

Get up and running with DotRun in under 10 minutes. This tutorial will walk you through installation, creating your first script, and setting up team collaboration.

## Prerequisites

- **Operating System**: Linux, macOS, or Windows (WSL)
- **Shell**: Bash 4.0+, Zsh, or Fish
- **Required**: Git (for version control)
- **Recommended**: A text editor you're comfortable with

## Step 1: Installation (2 minutes)

### One-Command Install

```bash
curl -fsSL https://raw.githubusercontent.com/jvPalma/dotrun/master/install.sh | sh
```

**What this does:**
- Downloads DotRun to `~/.config/dotrun`
- Installs the `dr` command to your PATH
- Sets up shell completion
- Creates initial directory structure

### Verify Installation

```bash
# Check version
dr --version

# List available example scripts
dr -l

# Get help
dr --help
```

**Expected output:**
```
DotRun v3.0.0
Available scripts:
  ai/gpt
  git/branchCleanup
  examples/hello-world
```

### Set Your Editor (Optional)

```bash
# Set your preferred editor
export EDITOR="code"    # VS Code
export EDITOR="vim"     # Vim
export EDITOR="nano"    # Nano

# Make it permanent
echo 'export EDITOR="code"' >> ~/.bashrc
```

## Step 2: Your First Script (3 minutes)

### Create a Simple Script

```bash
# Create your first script
dr add hello
```

This opens your editor with a template. Replace the content with:

```bash
#!/usr/bin/env bash
### DOC
# A friendly greeting script
# Usage: dr hello [name]
### DOC
set -euo pipefail

main() {
    local name="${1:-World}"
    echo "👋 Hello, $name!"
    echo "🎉 Your first DotRun script is working!"
}

main "$@"
```

Save and exit your editor.

### Run Your Script

```bash
# Run without arguments
dr hello

# Run with a name
dr hello "Developer"
```

**Expected output:**
```
👋 Hello, Developer!
🎉 Your first DotRun script is working!
```

### View Your Script's Documentation

```bash
# Show inline documentation
dr help hello

# Edit full documentation
dr edit:docs hello
```

## Step 3: Organize Your Scripts (2 minutes)

### Create Organized Scripts

```bash
# Create scripts in categories
dr add git/quick-status
dr add docker/cleanup
dr add utils/backup-home
```

### Add Useful Content

Let's make the git script actually useful:

```bash
# Edit the git status script
dr edit git/quick-status
```

Add this content:

```bash
#!/usr/bin/env bash
### DOC
# Quick git status with branch info and stash count
# Shows clean status with colors and helpful info
### DOC
set -euo pipefail

main() {
    if ! git rev-parse --git-dir >/dev/null 2>&1; then
        echo "❌ Not in a git repository"
        exit 1
    fi
    
    local branch=$(git branch --show-current)
    local stash_count=$(git stash list | wc -l)
    local status=$(git status --porcelain)
    
    echo "🌿 Branch: $branch"
    echo "📦 Stashed changes: $stash_count"
    
    if [[ -z "$status" ]]; then
        echo "✅ Working directory clean"
    else
        echo "📝 Uncommitted changes:"
        git status --short
    fi
}

main "$@"
```

### Test Your Organized Script

```bash
# Run from any git repository
cd ~/projects/some-repo
dr git/quick-status
```

### List Your Scripts

```bash
# Simple list
dr -l

# Detailed list with descriptions
dr -L
```

## Step 4: Team Collaboration (3 minutes)

### Import a Team Collection

```bash
# Import DotRun's example collection
dr import https://github.com/jvPalma/dotrun.git examples

# List all collections
dr collections list

# Use a script from the collection
dr examples/git/branchCleanup
```

### Create Your Own Collection

```bash
# Create a new collection directory
mkdir ~/my-team-scripts
cd ~/my-team-scripts

# Initialize as a git repository
git init
git remote add origin git@github.com:yourteam/scripts.git

# Export your personal scripts to share
dr export ~/.config/dotrun/bin ./shared-scripts

# Commit and push
git add .
git commit -m "Initial team scripts collection"
git push -u origin main
```

### Share Your Collection

Team members can now import your collection:

```bash
dr import git@github.com:yourteam/scripts.git team-tools
```

## Step 5: Advanced Features (Optional)

### Move and Rename Scripts

```bash
# Rename a script (preserves documentation)
dr move hello utils/greeting

# Reorganize scripts
dr move git/quick-status git/status-enhanced

# Run the moved script
dr utils/greeting "Team"
```

### Set Up Shell Completion

If completion wasn't set up automatically:

```bash
# For Bash - add to ~/.bashrc
echo 'source ~/.config/dotrun/dr_completion.bash' >> ~/.bashrc

# For Zsh - add to ~/.zshrc  
echo 'source ~/.config/dotrun/dr_completion.zsh' >> ~/.zshrc

# For Fish
cp ~/.config/dotrun/dr_completion.fish ~/.config/fish/completions/dr.fish

# Reload your shell
source ~/.bashrc  # or exec $SHELL
```

Test completion:

```bash
dr <TAB><TAB>          # Shows available scripts
dr git/<TAB><TAB>      # Shows git category scripts
dr edit <TAB><TAB>     # Shows scripts to edit
```

### Documentation Workflow

```bash
# View script help
dr help utils/greeting

# Edit comprehensive documentation
dr edit:docs utils/greeting

# View formatted documentation (if glow is installed)
dr docs utils/greeting
```

## Next Steps

### For Individual Developers

1. **Create Daily Workflow Scripts**:
   ```bash
   dr add dev/start-project
   dr add deploy/staging
   dr add testing/run-all
   ```

2. **Integrate with Your Dotfiles**:
   ```bash
   # If using yadm
   dr yadm-init
   
   # Manual integration
   ln -s ~/.config/dotrun ~/dotfiles/dotrun
   ```

3. **Explore Examples**:
   ```bash
   dr -L                          # See all available scripts
   dr examples/ai/gpt .           # AI code analysis
   dr examples/git/branchCleanup  # Git branch cleanup
   ```

### For Teams

1. **Set Up Team Collection**:
   - Create a shared repository
   - Export common scripts
   - Document team conventions

2. **Establish Workflow**:
   - Regular script updates
   - Code review for shared scripts
   - Documentation standards

3. **Advanced Collaboration**:
   - Multiple collections for different teams
   - Script namespacing strategies
   - Version management

## Common Issues & Solutions

### `dr: command not found`

**Solution**: Ensure `~/.local/bin` is in your PATH:
```bash
export PATH="$PATH:~/.local/bin"
echo 'export PATH="$PATH:~/.local/bin"' >> ~/.bashrc
```

### Scripts won't execute

**Solution**: Check permissions:
```bash
chmod +x ~/.config/dotrun/bin/your-script.sh
```

### Can't edit scripts

**Solution**: Set your EDITOR variable:
```bash
export EDITOR="nano"  # or your preferred editor
```

### Tab completion not working

**Solution**: Restart your shell or source the completion:
```bash
source ~/.config/dotrun/dr_completion.bash
# or exec $SHELL
```

## Summary

In this tutorial, you've:

✅ **Installed DotRun** with shell completion  
✅ **Created your first script** with documentation  
✅ **Organized scripts** into logical categories  
✅ **Set up team collaboration** with collections  
✅ **Learned advanced features** like move/rename  

**You now have:**
- A working DotRun installation
- Personal scripts organized in categories
- Understanding of team collaboration workflow
- Knowledge of documentation system
- Foundation for building complex automation

## What's Next?

- **[Script Development Best Practices](Script-Development-Best-Practices)** - Learn professional scripting patterns
- **[Team Collaboration Best Practices](Team-Collaboration-Best-Practices)** - Deep dive into team workflows
- **[Advanced Script Patterns](Advanced-Script-Patterns)** - Complex automation techniques
- **[Workflow Recipes](Workflow-Recipes)** - See real-world examples
- **[API Reference](API-Reference)** - Complete command documentation

**Happy scripting!** 🚀

---

*This tutorial should take about 10 minutes to complete. If you run into issues, check the [Troubleshooting Guide](Troubleshooting) or [create an issue](https://github.com/jvPalma/dotrun/issues).*
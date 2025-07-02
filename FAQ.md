# Frequently Asked Questions (FAQ)

[← Back to README](../../README.md) | [Home](Home.md) | [Troubleshooting →](Troubleshooting.md)

---

## Table of Contents
- [General Questions](#general-questions)
- [Installation & Setup](#installation--setup)
- [Script Management](#script-management)
- [Team Collaboration](#team-collaboration)
- [Technical Questions](#technical-questions)
- [Troubleshooting](#troubleshooting)

> **📖 Looking for specific documentation?**  
> Our wiki has been reorganized for better navigation. Find what you need:  
> • **Getting Started**: [Installation](Installation-Guide.md) → [User Guide](User-Guide.md)  
> • **Advanced Features**: [Configuration](Configuration-Management.md) → [Developer Experience](Developer-Experience.md)  
> • **Team Features**: [Team Workflows](Team-Workflows.md) includes collections and sharing  
> • **All Examples**: Consolidated in [Script Examples](Script-Examples.md)

## General Questions

### What is DotRun?

DotRun is a developer productivity tool that provides a unified, Git-backed script management system. It transforms your development workflow into a collection of well-documented, reusable commands accessible from anywhere in your system with the simple `drun` command.

### Who should use DotRun?

DotRun is designed for:
- Solo developers wanting to streamline personal workflows
- Development teams needing to share and standardize common tasks
- DevOps engineers managing complex deployment and maintenance scripts
- Anyone tired of remembering long command sequences

### How is DotRun different from aliases?

While aliases are great for simple commands, DotRun provides:
- **Documentation**: Built-in help for every script
- **Organization**: Category-based structure
- **Sharing**: Easy team collaboration through collections
- **Version Control**: Git integration for history and rollback
- **Validation**: Automatic linting and error checking

### Is DotRun free?

Yes! DotRun is open-source software released under the MIT license.

## Installation & Setup

### What are the system requirements?

- **OS**: Linux, macOS, or Windows (WSL)
- **Shell**: Bash 4.0+, Zsh, or Fish
- **Git**: Version 2.0+ (required)
- **Optional**: ShellCheck for linting, glow for markdown rendering

### Can I install DotRun without root/sudo access?

Yes! DotRun installs entirely in your home directory:
- Scripts go to `~/.local/bin/`
- Workspace is in `~/.config/dotrun/`
- No system-wide changes required

### How do I uninstall DotRun?

To completely remove DotRun:
```bash
# Remove the executable
rm ~/.local/bin/drun

# Remove the workspace
rm -rf ~/.config/dotrun

# Remove shell completions (example for bash)
rm ~/.config/bash_completion.d/drun
```

### Can I change the installation directory?

Yes, use custom paths during installation:
```bash
DRUN_PREFIX=/custom/path ./install.sh
```

Or set the `DRUN_HOME` environment variable:
```bash
export DRUN_HOME=/custom/dotrun/home
```

## Script Management

### How do I organize scripts into categories?

Use forward slashes to create categories:
```bash
drun add git/cleanup        # Creates in git/ category
drun add deploy/staging     # Creates in deploy/ category
drun add utils/backup       # Creates in utils/ category
```

### Can I use scripts from other directories?

Yes! You can:
1. Symlink external scripts: `ln -s /path/to/script ~/.config/dotrun/bin/myscript`
2. Import collections: `drun collection import /path/to/collection.tar.gz`
3. Source external scripts in your DotRun scripts

### How do I share scripts with my team?

Use collections:
```bash
# Export scripts
drun collection export team-tools ~/team-tools.tar.gz

# Team members import
drun collection import ~/team-tools.tar.gz
```

Or use Git:
```bash
cd ~/.config/dotrun
git remote add team https://github.com/team/dotrun-scripts
git pull team main
```

### Can scripts call other DotRun scripts?

Yes! Scripts can call each other:
```bash
#!/usr/bin/env bash
# In deploy/production

# First run staging tests
drun test/staging || exit 1

# Then deploy
echo "Deploying to production..."
```

## Team Collaboration

### How do we handle script conflicts?

When importing collections with conflicts:
```bash
# Skip existing scripts
drun collection import tools.tar.gz --skip-existing

# Use prefix to avoid conflicts
drun collection import tools.tar.gz --prefix team-

# Force overwrite (careful!)
drun collection import tools.tar.gz --force
```

### Can we have private and shared scripts?

Yes! Organize scripts by visibility:
```bash
~/.config/dotrun/bin/
├── personal/     # Git-ignored personal scripts
├── team/         # Shared team scripts
└── public/       # Open source scripts
```

Add to `.gitignore`:
```
bin/personal/
```

### How do we version control scripts?

DotRun workspace is a Git repository:
```bash
cd ~/.config/dotrun
git add .
git commit -m "Add deployment scripts"
git tag v1.0.0
git push origin main
```

### Can different team members have different versions?

Yes! Use Git branches:
```bash
# Stable version
git checkout main

# Development version
git checkout develop

# Personal modifications
git checkout -b personal/customizations
```

## Technical Questions

### What shell does DotRun use?

DotRun respects the shebang in your scripts:
- `#!/usr/bin/env bash` - Uses bash
- `#!/usr/bin/env python3` - Uses Python
- `#!/usr/bin/env node` - Uses Node.js

Default is bash if no shebang is specified.

### Can I write scripts in languages other than bash?

Yes! DotRun supports any executable script:
```python
#!/usr/bin/env python3
### DOC
# Python script example
### DOC

print("Hello from Python!")
```

```javascript
#!/usr/bin/env node
### DOC
# Node.js script example
### DOC

console.log("Hello from Node.js!");
```

### How does script discovery work?

DotRun searches for executable files in:
1. `~/.config/dotrun/bin/` (root level)
2. `~/.config/dotrun/bin/*/` (category directories)
3. Follows symlinks to external scripts

### Can I debug DotRun scripts?

Yes! Use standard debugging techniques:
```bash
# Enable debug mode
set -x  # In your script

# Or run with bash debug
bash -x ~/.config/dotrun/bin/myscript

# Or add debug flag
if [[ "${DEBUG:-}" == "true" ]]; then
    set -x
fi
```

### How do I handle script dependencies?

Document and check dependencies:
```bash
#!/usr/bin/env bash
### DOC
# Dependencies:
#   - jq: JSON processing
#   - curl: HTTP requests
### DOC

# Check dependencies
for cmd in jq curl; do
    if ! command -v "$cmd" &> /dev/null; then
        echo "Error: $cmd is required but not installed"
        exit 1
    fi
done
```

## Troubleshooting

### Why is tab completion not working?

1. Ensure completion files are sourced in your shell RC:
   ```bash
   # Bash: ~/.bashrc
   source ~/.config/dotrun/completions/drun-completion.bash
   
   # Zsh: ~/.zshrc
   source ~/.config/dotrun/completions/drun-completion.zsh
   ```

2. Reload your shell: `source ~/.bashrc`

### Scripts aren't appearing in `drun -l`

Check that scripts are:
1. Executable: `chmod +x ~/.config/dotrun/bin/scriptname`
2. In the correct directory
3. Not hidden (starting with `.`)

### How do I fix "command not found: drun"?

Add `~/.local/bin` to your PATH:
```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

### Can I use DotRun in CI/CD pipelines?

Yes! Install and use in CI:
```yaml
# GitHub Actions example
- name: Install DotRun
  run: |
    curl -fsSL https://raw.githubusercontent.com/jvPalma/dotrun/master/install.sh | bash
    echo "$HOME/.local/bin" >> $GITHUB_PATH

- name: Run deployment
  run: drun deploy/production
```

### How do I report bugs or request features?

- Report bugs: [GitHub Issues](https://github.com/jvPalma/dotrun/issues)
- Request features: [GitHub Discussions](https://github.com/jvPalma/dotrun/discussions)
- Contribute: See [Contributing Guide](../../CONTRIBUTING.md)

---

**Still have questions?** Check the [Troubleshooting Guide](Troubleshooting.md) or open an issue on [GitHub](https://github.com/jvPalma/dotrun/issues).

[← Back to README](../../README.md) | [Home](Home.md) | [Troubleshooting →](Troubleshooting.md) | [Top ↑](#frequently-asked-questions-faq)
# DotRun Wiki

**Welcome to the comprehensive DotRun documentation!**

DotRun is a specialized script management and team collaboration tool designed to work alongside your existing dotfile manager. It focuses on executable scripts, team collaboration, and script collections while keeping your personal configurations separate.

## Quick Start

- **New User?** Start with the [Installation Guide](Installation-Guide)
- **Setting up teams?** Check out [Team Collaboration](Team-Collaboration)
- **Using dotfile managers?** See [Dotfile Manager Integration](Dotfile-Manager-Integration)
- **Need help?** Visit [Troubleshooting](Troubleshooting)

## What is DotRun?

DotRun solves the common problem of script management in development teams. While dotfile managers like yadm and chezmoi handle your personal configurations beautifully, they weren't designed for sharing executable scripts across teams or managing script collections.

### Key Principles

1. **Separation of Concerns**: Personal configs (dotfiles) vs executable tools (DotRun)
2. **Team Collaboration**: Share script collections without sharing personal settings
3. **Non-Invasive**: Works with your existing dotfile workflow
4. **Script-Focused**: Optimized for executable scripts and automation tools

### Core Features

- **Fast Script Access** - Run scripts with `drun scriptname` from anywhere
- **Team Collections** - Import/export script repositories for team sharing
- **Dotfile Integration** - Seamless integration with yadm, chezmoi, and others
- **Smart Discovery** - Tree-view listing with descriptions and namespaces
- **Built-in Documentation** - Markdown docs alongside every script
- **Automatic Linting** - ShellCheck integration for bash scripts
- **Interactive Tools** - Rich CLI interfaces with colors and progress indicators

## Architecture Overview

```
~/.config/dotrun/
├── bin/                      # Personal executable scripts by category
├── helpers/                  # Shared utility libraries
├── docs/                     # Personal script documentation
├── collections/              # Team script collections (imported repos)
├── drun                      # Main CLI executable
└── drun_completion.*         # Shell completion scripts
```

## Navigation

### Getting Started
- [Installation Guide](Installation-Guide) - Complete installation instructions
- [Quick Start Tutorial](Installation-Guide#quick-start-tutorial) - Get running in 5 minutes
- [Shell Completion Setup](Installation-Guide#shell-completion-setup) - Enhanced tab completion

### Core Functionality
- [Script Development Guide](Script-Development-Guide) - Creating and managing scripts
- [Team Collaboration](Team-Collaboration) - Collection management and sharing
- [Dotfile Manager Integration](Dotfile-Manager-Integration) - yadm, chezmoi, and others

### Advanced Usage
- [Example Workflows](Example-Workflows) - Real-world scenarios and use cases
- [Best Practices](Best-Practices) - Recommended patterns and conventions
- [Troubleshooting](Troubleshooting) - Common issues and solutions

## Popular Use Cases

### Individual Developers
- **Personal Automation**: Quick access to frequently used scripts
- **Project Tools**: Per-project utilities and build scripts
- **Development Workflow**: Git utilities, testing tools, deployment scripts

### Development Teams
- **Shared Tooling**: Common deployment, testing, and utility scripts
- **Onboarding**: New team members get instant access to team tools
- **Environment Setup**: Consistent development environment scripts

### Organizations
- **Cross-Team Collaboration**: Share utility scripts across multiple teams
- **Standardization**: Enforce common tooling and practices
- **Security**: Centralized script management with access controls

## Example Commands

```bash
# Personal script management
drun add git/my-branch-tool              # Create new script
drun git/my-branch-tool                  # Run script
drun -L                                  # List all scripts with descriptions

# Team collaboration
drun import https://github.com/team/scripts.git team-tools
drun team-tools/deploy-staging           # Use team script
drun collections list                    # View all collections

# Integration with dotfiles
drun yadm-init                          # Integrate with yadm
# Your personal scripts become part of your dotfiles
```

## Getting Help

- **Inline Help**: Use `drun help [script-name]` for script-specific documentation
- **Command Help**: Run `drun --help` for CLI usage
- **Documentation**: Each script includes markdown documentation
- **Community**: Check GitHub issues for common questions

## Contributing

DotRun is open source and welcomes contributions:

- **Bug Reports**: Found an issue? Report it on GitHub
- **Feature Requests**: Ideas for improvements are welcome
- **Script Collections**: Share your useful script collections
- **Documentation**: Help improve these docs

## What's New

Recent features and improvements:

- **Enhanced Team Collaboration**: Improved collection management
- **Better Shell Integration**: Comprehensive completion support
- **Linting Integration**: Automatic ShellCheck validation
- **Improved Documentation**: Rich markdown rendering support
- **Cross-Platform Support**: Linux, macOS, and Windows (WSL)

---

## Quick Reference

| Command | Description |
|---------|-------------|
| `drun scriptname` | Run a script |
| `drun -l` | List script names |
| `drun -L` | List scripts with descriptions |
| `drun add name` | Create new script |
| `drun edit name` | Edit existing script |
| `drun help name` | Show script documentation |
| `drun import <repo>` | Import team collection |
| `drun collections list` | List all collections |

**Ready to get started?** Head to the [Installation Guide](Installation-Guide) to set up DotRun on your system.

---

*This wiki covers DotRun v2.0+. For older versions, see the legacy documentation in the repository.*
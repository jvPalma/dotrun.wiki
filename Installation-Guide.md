# Installation Guide

This guide covers all installation methods for DotRun, from quick one-liners to custom setups and integration with existing dotfile managers.

## Quick Installation

### One-Liner Install (Recommended)

The fastest way to get DotRun running:

```bash
# Using curl (recommended)
curl -fsSL https://raw.githubusercontent.com/jvPalma/dotrun/master/install.sh | sh

# Using wget
wget -qO- https://raw.githubusercontent.com/jvPalma/dotrun/master/install.sh | sh
```

**What this does:**
1. Downloads and copies DotRun to `~/.config/dotrun`
2. Installs the `drun` binary to your PATH
3. Sets up shell completion for your detected shell
4. Verifies installation and shows next steps

### Custom Location Install

Want to install the `drun` binary to a specific location?

```bash
# Install to ~/.local/bin
DOTRUN_BIN_DIR="$HOME/.local/bin" curl -fsSL https://raw.githubusercontent.com/jvPalma/dotrun/master/install.sh | sh

# Install to /usr/local/bin (requires sudo)
DOTRUN_BIN_DIR="/usr/local/bin" curl -fsSL https://raw.githubusercontent.com/jvPalma/dotrun/master/install.sh | sh

# Install to custom directory
DOTRUN_BIN_DIR="/path/to/custom/bin" curl -fsSL https://raw.githubusercontent.com/jvPalma/dotrun/master/install.sh | sh
```

**Note:** Make sure your custom directory is in your `$PATH`.

## Manual Installation Methods

### Git Clone Method

For developers who prefer to see what they're installing:

```bash
# Clone the repository
git clone https://github.com/jvPalma/dotrun.git
cd dotrun

# Run the installer
./install.sh

# Optional: Specify custom binary location
DOTRUN_BIN_DIR="$HOME/.local/bin" ./install.sh
```

### Manual Step-by-Step

If you want full control over the installation:

```bash
# 1. Create DotRun directory
mkdir -p ~/.config/dotrun

# 2. Download or clone the repository
git clone https://github.com/jvPalma/dotrun.git /tmp/dotrun-install

# 3. Copy files to config directory
cp -r /tmp/dotrun-install/* ~/.config/dotrun/

# 4. Make the main script executable
chmod +x ~/.config/dotrun/drun

# 5. Create symlink or copy to PATH location
ln -sf ~/.config/dotrun/drun ~/.local/bin/drun
# OR copy it
cp ~/.config/dotrun/drun ~/.local/bin/drun

# 6. Set up shell completion (see below)

# 7. Clean up
rm -rf /tmp/dotrun-install
```

## Shell Completion Setup

DotRun provides intelligent tab completion for all supported shells.

### Automatic Setup

The installer attempts to set up completion automatically by adding a source line to your shell's RC file. If this doesn't work, use the manual methods below.

### Manual Completion Setup

#### Bash

Add to your `~/.bashrc`:

```bash
# DotRun completion
if [ -f ~/.config/dotrun/drun_completion.bash ]; then
    source ~/.config/dotrun/drun_completion.bash
fi
```

Then reload your shell:
```bash
source ~/.bashrc
```

#### Zsh

Add to your `~/.zshrc`:

```bash
# DotRun completion
if [ -f ~/.config/dotrun/drun_completion.zsh ]; then
    source ~/.config/dotrun/drun_completion.zsh
fi
```

Then reload your shell:
```bash
source ~/.zshrc
```

#### Fish

Copy the completion file to Fish's completion directory:

```bash
# Create Fish completions directory if it doesn't exist
mkdir -p ~/.config/fish/completions

# Copy DotRun completion
cp ~/.config/dotrun/drun_completion.fish ~/.config/fish/completions/drun.fish
```

Fish will automatically load the completion on next restart.

### Testing Completion

After setup, test completion by typing:

```bash
drun <TAB>        # Should show available scripts
drun -<TAB>       # Should show available options
drun add <TAB>    # Should complete script names
```

## System Requirements

### Operating Systems

- **Linux** - All distributions (tested on Ubuntu, Debian, CentOS, Arch)
- **macOS** - 10.15+ (Catalina and newer)
- **Windows** - WSL 1 or WSL 2 (Windows Subsystem for Linux)

### Required Software

#### Core Requirements

- **Bash 4.0+** - For script execution and main CLI
- **Git 2.0+** - For version control and collection management
- **Standard Unix Tools** - grep, awk, sed, find (usually pre-installed)

#### Optional but Recommended

- **ShellCheck** - For bash script linting and validation
- **glow** - For beautiful markdown documentation rendering
- **jq** - For JSON processing in some advanced scripts
- **curl or wget** - For network operations and collection imports

### Installing Dependencies

#### Ubuntu/Debian

```bash
# Core requirements (usually already installed)
sudo apt update
sudo apt install bash git grep gawk sed findutils

# Optional but recommended
sudo apt install shellcheck glow jq curl

# If glow is not available in your package manager
curl -fsSL https://github.com/charmbracelet/glow/releases/download/v1.5.1/glow_1.5.1_linux_amd64.deb -o glow.deb
sudo dpkg -i glow.deb
rm glow.deb
```

#### CentOS/RHEL/Fedora

```bash
# Core requirements
sudo dnf install bash git grep gawk sed findutils

# Optional tools
sudo dnf install ShellCheck jq curl

# Install glow manually
curl -fsSL https://github.com/charmbracelet/glow/releases/download/v1.5.1/glow-1.5.1-1.x86_64.rpm -o glow.rpm
sudo rpm -i glow.rpm
rm glow.rpm
```

#### macOS

```bash
# Using Homebrew (recommended)
brew install bash git shellcheck glow jq

# Using MacPorts
sudo port install bash git shellcheck jq
```

#### Arch Linux

```bash
# Core and optional tools
sudo pacman -S bash git shellcheck jq curl

# Install glow from AUR
yay -S glow
# OR manually
git clone https://aur.archlinux.org/glow.git
cd glow && makepkg -si
```

## Post-Installation Setup

### Verify Installation

Check that everything is working:

```bash
# Verify drun is in PATH
which drun
# Should show: /path/to/drun

# Test basic functionality
drun --version
drun --help

# List example scripts (should show built-in examples)
drun -l
```

### Initial Configuration

Create your first personal script:

```bash
# Create a simple test script
drun add test/hello

# This opens your editor with a template
# Add some content, save, and exit

# Run your new script
drun test/hello
```

### Set Up Your Editor

DotRun respects the `$EDITOR` environment variable:

```bash
# Set your preferred editor
export EDITOR="code"        # Visual Studio Code
export EDITOR="vim"         # Vim
export EDITOR="nano"        # Nano
export EDITOR="emacs"       # Emacs

# Make it permanent by adding to your shell RC file
echo 'export EDITOR="code"' >> ~/.bashrc
```

## Quick Start Tutorial

### 1. Verify Installation

```bash
drun --version
# Should show DotRun version information
```

### 2. Explore Built-in Examples

```bash
# List all available scripts
drun -L

# Try the AI GPT script (analyzes codebases)
drun ai/gpt .

# Try the Git branch cleanup tool
drun git/branchCleanup
```

### 3. Create Your First Script

```bash
# Create a personal utility script
drun add utils/mytest

# Edit it (opens in your $EDITOR)
drun edit utils/mytest

# Add documentation
drun edit:docs utils/mytest

# Run it
drun utils/mytest
```

### 4. Explore Team Features

```bash
# Import a demo collection
drun import https://github.com/jvPalma/dotrun.git demo

# List collections
drun collections list

# Use a collection script
drun demo/example-script
```

### 5. Integration with Your Dotfiles

If you use a dotfile manager like yadm:

```bash
# Integrate with your existing yadm setup
drun yadm-init

# Your personal scripts are now part of your dotfiles
```

## Updating DotRun

### Automatic Update

Re-run the installer to update to the latest version:

```bash
curl -fsSL https://raw.githubusercontent.com/jvPalma/dotrun/master/install.sh | sh
```

### Manual Update

```bash
# Navigate to your DotRun directory
cd ~/.config/dotrun

# If it's a git repository, pull updates
git pull origin master

# Otherwise, re-download
cd /tmp
git clone https://github.com/jvPalma/dotrun.git dotrun-update
cp -r dotrun-update/* ~/.config/dotrun/
rm -rf dotrun-update
```

### Backup Before Updates

It's good practice to backup your personal scripts:

```bash
# Backup your personal bin and docs
tar -czf ~/dotrun-backup-$(date +%Y%m%d).tar.gz ~/.config/dotrun/bin ~/.config/dotrun/docs

# Or if using git
cd ~/.config/dotrun
git add -A
git commit -m "Backup before update $(date)"
```

## Uninstallation

If you need to remove DotRun:

```bash
# Remove the drun binary (adjust path as needed)
rm ~/.local/bin/drun

# Remove DotRun configuration
rm -rf ~/.config/dotrun

# Remove shell completion lines from your RC files
# Edit ~/.bashrc, ~/.zshrc, or ~/.config/fish/config.fish
# and remove lines that source DotRun completion files

# Remove Fish completion file
rm ~/.config/fish/completions/drun.fish
```

## Troubleshooting Installation

### Common Issues

#### "drun: command not found"

**Cause:** The `drun` binary is not in your PATH.

**Solutions:**
```bash
# Check where drun was installed
find ~ -name "drun" -type f 2>/dev/null

# Add the directory to your PATH
export PATH="$PATH:/path/to/directory/containing/drun"

# Make it permanent
echo 'export PATH="$PATH:/path/to/directory/containing/drun"' >> ~/.bashrc
```

#### "Permission denied" when running drun

**Cause:** The drun script is not executable.

**Solution:**
```bash
chmod +x ~/.config/dotrun/drun
chmod +x ~/.local/bin/drun  # or wherever you installed it
```

#### Completion not working

**Cause:** Completion files not properly sourced.

**Solutions:**
```bash
# Check if completion files exist
ls ~/.config/dotrun/drun_completion.*

# Manually source for testing
source ~/.config/dotrun/drun_completion.bash  # or .zsh

# Restart your shell
exec $SHELL
```

#### "curl: command not found" or "wget: command not found"

**Cause:** Neither curl nor wget is installed.

**Solution:**
```bash
# Ubuntu/Debian
sudo apt install curl wget

# CentOS/RHEL/Fedora
sudo dnf install curl wget

# macOS
brew install curl wget
```

### Getting Help

If you encounter issues not covered here:

1. Check the [Troubleshooting page](Troubleshooting) for more detailed solutions
2. Search existing [GitHub issues](https://github.com/jvPalma/dotrun/issues)
3. Create a new issue with:
   - Your operating system and version
   - Shell type and version (`echo $SHELL` and `$SHELL --version`)
   - Installation method used
   - Complete error message
   - Output of `env | grep -i path`

---

**Next Steps:**
- [Script Development Guide](Script-Development-Guide) - Learn to create and manage scripts
- [Team Collaboration](Team-Collaboration) - Set up team script sharing
- [Dotfile Manager Integration](Dotfile-Manager-Integration) - Integrate with your existing dotfiles
# Troubleshooting Guide

[← FAQ](FAQ.md) | [Home](Home.md) | [Support →](Home.md#support--community)

---

## Table of Contents
- [Installation Issues](#installation-issues)
- [Script Execution Problems](#script-execution-problems)
- [Shell Completion Issues](#shell-completion-issues)
- [Git Integration Problems](#git-integration-problems)
- [Performance Issues](#performance-issues)
- [Configuration Problems](#configuration-problems)
- [Common Error Messages](#common-error-messages)
- [Debug Mode](#debug-mode)
- [Getting Help](#getting-help)

## Installation Issues

### Installation Script Fails

**Problem**: The installation script exits with an error.

**Solutions**:

1. **Check prerequisites**:
   ```bash
   # Verify bash version
   bash --version  # Need 4.0+
   
   # Check Git
   git --version   # Need 2.0+
   
   # Check curl
   curl --version
   ```

2. **Manual installation**:
   ```bash
   # Create directories
   mkdir -p ~/.local/bin ~/.config/dotrun/{bin,docs,templates}
   
   # Download drun
   curl -o ~/.local/bin/drun \
     https://raw.githubusercontent.com/jvPalma/dotrun/master/drun
   chmod +x ~/.local/bin/drun
   
   # Initialize Git
   cd ~/.config/dotrun && git init
   ```

3. **Permission issues**:
   ```bash
   # Ensure directories are writable
   chmod 755 ~/.local/bin
   chmod 755 ~/.config
   ```

### Command Not Found: drun

**Problem**: After installation, `drun` command is not found.

**Solutions**:

1. **Add to PATH**:
   ```bash
   # Add to ~/.bashrc, ~/.zshrc, or ~/.config/fish/config.fish
   export PATH="$HOME/.local/bin:$PATH"
   
   # Reload shell
   source ~/.bashrc  # or ~/.zshrc
   ```

2. **Verify installation**:
   ```bash
   # Check if drun exists
   ls -la ~/.local/bin/drun
   
   # Test direct execution
   ~/.local/bin/drun --version
   ```

3. **Check PATH**:
   ```bash
   echo $PATH | tr ':' '\n' | grep -E "(local/bin|\.local/bin)"
   ```

### Shell Completion Not Working

**Problem**: Tab completion doesn't work after installation.

**Solutions**:

1. **Bash**:
   ```bash
   # Check if completion file exists
   ls ~/.config/dotrun/completions/drun-completion.bash
   
   # Source in ~/.bashrc
   echo 'source ~/.config/dotrun/completions/drun-completion.bash' >> ~/.bashrc
   source ~/.bashrc
   ```

2. **Zsh**:
   ```bash
   # Add to fpath in ~/.zshrc
   echo 'fpath=(~/.config/dotrun/completions $fpath)' >> ~/.zshrc
   echo 'autoload -U compinit && compinit' >> ~/.zshrc
   source ~/.zshrc
   ```

3. **Fish**:
   ```bash
   # Copy completion file
   cp ~/.config/dotrun/completions/drun.fish \
      ~/.config/fish/completions/
   ```

## Script Execution Problems

### Permission Denied

**Problem**: Scripts fail with "Permission denied" error.

**Solutions**:

1. **Make executable**:
   ```bash
   chmod +x ~/.config/dotrun/bin/scriptname
   
   # Fix all scripts
   find ~/.config/dotrun/bin -type f -exec chmod +x {} \;
   ```

2. **Check shebang**:
   ```bash
   # Ensure first line is correct
   head -1 ~/.config/dotrun/bin/scriptname
   # Should be: #!/usr/bin/env bash
   ```

### Script Not Found

**Problem**: `drun scriptname` returns "script not found".

**Solutions**:

1. **Verify location**:
   ```bash
   # List all scripts
   drun -l
   
   # Check specific script
   ls -la ~/.config/dotrun/bin/scriptname
   ```

2. **Check categories**:
   ```bash
   # If script is in category
   drun category/scriptname
   
   # List category scripts
   drun -l category/
   ```

3. **Case sensitivity**:
   ```bash
   # Scripts are case-sensitive
   drun MyScript  # Different from
   drun myscript
   ```

### Script Fails Silently

**Problem**: Script exits without output or error.

**Solutions**:

1. **Enable debug mode**:
   ```bash
   # Run with bash debug
   bash -x ~/.config/dotrun/bin/scriptname
   
   # Or set in script
   set -x  # Enable debug
   set -e  # Exit on error
   ```

2. **Check exit codes**:
   ```bash
   drun scriptname
   echo $?  # Check exit code
   ```

3. **Add error handling**:
   ```bash
   #!/usr/bin/env bash
   set -euo pipefail
   trap 'echo "Error on line $LINENO"' ERR
   ```

## Shell Completion Issues

### Completions Not Loading

**Problem**: Completions don't work even after sourcing.

**Solutions**:

1. **Check bash-completion**:
   ```bash
   # Install bash-completion package
   # macOS
   brew install bash-completion
   
   # Ubuntu/Debian
   sudo apt install bash-completion
   ```

2. **Verify completion function**:
   ```bash
   # Check if function is loaded
   type _drun_completions
   ```

3. **Manual load**:
   ```bash
   # Force reload
   source ~/.config/dotrun/completions/drun-completion.bash
   complete -p drun  # Verify
   ```

### Slow Completion

**Problem**: Tab completion is slow.

**Solutions**:

1. **Reduce script count**:
   ```bash
   # Archive unused scripts
   mkdir ~/.config/dotrun/archive
   mv ~/.config/dotrun/bin/old-* ~/.config/dotrun/archive/
   ```

2. **Optimize completion**:
   ```bash
   # Use simple completion
   export DRUN_SIMPLE_COMPLETION=1
   ```

## Git Integration Problems

### Git Not Initialized

**Problem**: Git commands fail in DotRun directory.

**Solutions**:

```bash
cd ~/.config/dotrun
git init
git add .
git commit -m "Initial commit"
```

### Merge Conflicts

**Problem**: Conflicts when syncing with team repository.

**Solutions**:

1. **Resolve conflicts**:
   ```bash
   # See conflicts
   git status
   
   # Edit conflicted files
   drun edit conflicted-script
   
   # Mark resolved
   git add bin/conflicted-script
   git commit
   ```

2. **Prevent conflicts**:
   ```bash
   # Use branches
   git checkout -b personal
   
   # Keep team scripts separate
   git checkout team-scripts -- bin/team/
   ```

## Performance Issues

### Slow Script Listing

**Problem**: `drun -l` takes too long.

**Solutions**:

1. **Reduce search scope**:
   ```bash
   # List specific category
   drun -l git/
   
   # Limit depth
   export DRUN_MAX_DEPTH=2
   ```

2. **Clean up**:
   ```bash
   # Remove non-scripts
   find ~/.config/dotrun/bin -type f ! -executable -delete
   
   # Remove empty directories
   find ~/.config/dotrun/bin -type d -empty -delete
   ```

### High Memory Usage

**Problem**: DotRun operations use too much memory.

**Solutions**:

1. **Limit operations**:
   ```bash
   # Process files in batches
   export DRUN_BATCH_SIZE=50
   ```

2. **Clear cache**:
   ```bash
   # If using completion cache
   rm -rf ~/.cache/dotrun/
   ```

## Configuration Problems

### Environment Variables Not Loading

**Problem**: Scripts can't access configured variables.

**Solutions**:

1. **Check sourcing**:
   ```bash
   # In script
   source "$DRUN_HOME/env"
   
   # Or
   [[ -f "$DRUN_HOME/env" ]] && source "$DRUN_HOME/env"
   ```

2. **Export variables**:
   ```bash
   # In env file
   export VAR_NAME="value"  # Don't forget export!
   ```

### Config File Syntax Errors

**Problem**: Configuration files cause errors.

**Solutions**:

1. **Validate bash syntax**:
   ```bash
   bash -n ~/.config/dotrun/env
   ```

2. **Check YAML/JSON**:
   ```bash
   # Validate YAML
   yamllint ~/.config/dotrun/config.yml
   
   # Validate JSON
   jq . ~/.config/dotrun/config.json
   ```

## Common Error Messages

### "bad interpreter"

**Error**: `/usr/bin/env: bad interpreter: No such file or directory`

**Solution**:
```bash
# Fix line endings (Windows issue)
dos2unix ~/.config/dotrun/bin/scriptname

# Or use sed
sed -i 's/\r$//' ~/.config/dotrun/bin/scriptname
```

### "syntax error near unexpected token"

**Error**: Bash syntax error in script.

**Solution**:
```bash
# Check with shellcheck
shellcheck ~/.config/dotrun/bin/scriptname

# Common issues:
# - Missing quotes around variables
# - Unmatched brackets or parentheses
# - Windows line endings
```

### "command not found" (in script)

**Error**: Script can't find commands.

**Solution**:
```bash
# Use full paths or ensure PATH
export PATH="/usr/local/bin:/usr/bin:/bin:$PATH"

# Or use command -v
if ! command -v sometool &> /dev/null; then
    echo "sometool is required"
    exit 1
fi
```

## Debug Mode

### Enable Global Debug

Set debug for all DotRun operations:

```bash
# Enable debug
export DRUN_DEBUG=1

# Verbose output
export DRUN_VERBOSE=1

# Trace execution
export DRUN_TRACE=1
```

### Debug Specific Script

```bash
# Method 1: Bash debug
bash -x ~/.config/dotrun/bin/scriptname

# Method 2: In script
#!/usr/bin/env bash
[[ "${DEBUG:-}" == "1" ]] && set -x

# Method 3: Temporary
DEBUG=1 drun scriptname
```

### Debug Output

Add debug helpers:

```bash
debug() {
    [[ "${DEBUG:-}" == "1" ]] && echo "DEBUG: $*" >&2
}

debug "Variable X = $X"
debug "Entering function Y"
```

## Getting Help

### Gather Information

When reporting issues, include:

```bash
# System info
drun --info > drun-info.txt

# Version
drun --version >> drun-info.txt

# Shell version
echo $SHELL >> drun-info.txt
$SHELL --version >> drun-info.txt

# Script list
drun -l >> drun-info.txt

# Error output
drun problematic-script 2>&1 | tee error.log
```

### Community Support

- **GitHub Issues**: [Report bugs](https://github.com/jvPalma/dotrun/issues)
- **Discussions**: [Ask questions](https://github.com/jvPalma/dotrun/discussions)
- **Wiki**: [Read documentation](Home.md)

### Quick Fixes Checklist

- [ ] PATH includes `~/.local/bin`
- [ ] Scripts are executable (`chmod +x`)
- [ ] Shell completions are sourced
- [ ] Git is initialized in `~/.config/dotrun`
- [ ] No syntax errors (`shellcheck`)
- [ ] Correct line endings (Unix, not Windows)
- [ ] Dependencies are installed
- [ ] Environment variables are exported

---

**Still having issues?** Open a [GitHub issue](https://github.com/jvPalma/dotrun/issues) with your debug information.

[← FAQ](FAQ.md) | [Home](Home.md) | [Top ↑](#troubleshooting-guide)
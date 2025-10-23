# Architecture Overview
**Understanding DotRun's design principles and system architecture**

## Core Design Principles

### 1. Separation of Concerns
DotRun separates personal configurations from executable automation tools:

```
Personal Configs (dotfiles)    Executable Tools (DotRun)
├── .bashrc                   ├── deployment scripts
├── .vimrc                    ├── development tools  
├── .gitconfig                ├── testing utilities
└── personal settings         └── team automations
```

**Why this matters:**
- Personal configs remain private and customized
- Automation tools can be shared across teams
- No conflicts between personal preferences and team workflows

### 2. Non-Invasive Integration
DotRun works alongside existing dotfile managers without interference:

```
Your Existing Setup + DotRun
├── yadm/chezmoi/stow        # Manages personal configs
└── DotRun                   # Manages automation scripts
```

### 3. Git-Native Collaboration
Collections use standard Git workflows for team collaboration:

```
Team Workflow
Developer A ──┐
Developer B ──┼─→ Git Repository ──→ Collection Import
Developer C ──┘
```

## System Architecture

### Directory Structure

**Tool Files** (`~/.local/share/dotrun/`):
```bash
~/.local/share/dotrun/
├── dr                        # Main binary
├── collections.conf          # Installed collections registry
└── shell/                    # Shell-specific files
    ├── bash/
    ├── zsh/
    └── fish/
```

**User Content** (`~/.config/dotrun/`):
```bash
~/.config/dotrun/
├── collections/              # Persistent git clones of collections
│   ├── <collection-name>/
│   │   ├── .git/            # Full git repository
│   │   ├── dotrun.collection.yml  # Collection metadata
│   │   ├── scripts/         # Collection scripts
│   │   ├── aliases/         # Collection aliases
│   │   ├── helpers/         # Collection helpers
│   │   └── configs/         # Collection configs
│
├── scripts/                  # Imported (copied) scripts
├── aliases/                  # Imported (copied) aliases
├── helpers/                  # Imported (copied) helpers
├── configs/                  # Imported (copied) configs
│
└── .dr-hashes/              # SHA256 tracking for imported files
    └── <resource-basename>.sha256  # Original hash for modification detection
```

**Collections Tracking Format** (`~/.local/share/dotrun/collections.conf`):
```bash
# Format: name|repository|version|last_sync_timestamp
# Example:
dotrun|https://github.com/jvPalma/dotrun.git|3.0.0|1729612800
```

### Script Resolution Path
When you run `dr script-name`, DotRun searches in this order:

```
1. Personal Scripts
   ~/.config/dotrun/bin/script-name.sh
   ~/.config/dotrun/bin/*/script-name.sh

2. Collections (in import order)
   ~/.config/dotrun/collections/collection1/bin/script-name.sh
   ~/.config/dotrun/collections/collection2/bin/script-name.sh
   
3. Namespaced Scripts
   collection-name/script-name
   category/script-name
```

### Script Execution Flow

```mermaid
graph TD
    A[dr script-name] --> B{Script exists?}
    B -->|No| C[Show error + suggestions]
    B -->|Yes| D[Check permissions]
    D -->|Denied| E[Show permission error]
    D -->|OK| F[Validate dependencies]
    F -->|Missing| G[Show dependency error]
    F -->|OK| H[Execute script]
    H --> I[Return exit code]
```

## Component Architecture

### 1. Core CLI (`dr`)
The main executable handles:
- Command parsing and routing
- Script discovery and resolution
- Error handling and user feedback
- Shell completion generation

**Key responsibilities:**
```bash
# Command routing
dr add script-name        → script_create()
dr edit script-name       → script_edit()
dr script-name           → script_execute()
dr collections list      → collections_list()
```

### 2. Script Management System
Handles personal script lifecycle:

```
Create → Edit → Test → Document → Share
  ↓       ↓      ↓        ↓        ↓
 add    edit   run     edit:docs  export
```

**Features:**
- Template generation for new scripts
- In-place editing with `$EDITOR`
- Documentation co-location
- Script validation and linting

### 3. Collection Management System
Manages team collaboration through Git-based collections:

```
Remote Repository → Local Import → Script Availability
       ↓                ↓              ↓
   Git repo        ~/.config/      dr collection/
   with scripts    dotrun/         script-name
                   collections/
```

**Capabilities:**
- Git repository cloning and updates
- Version management with tags/branches
- Dependency resolution between collections
- Conflict resolution for script names

#### Collection Storage Architecture

**Copy-Based vs Symlink Architecture**

DotRun v3.0.0 uses a copy-based model:

**Behavior:**
- Import copies files from the collection clone into `~/.config/dotrun/{scripts,aliases,helpers,configs}/`
- SHA256 hashes are recorded under `~/.config/dotrun/.dr-hashes/` to detect local edits

**Why Copy-Based:**
- Users can safely edit imported files without touching the collection clone
- Updates become deterministic: hash match ⇒ safe to replace; hash mismatch ⇒ present choices
- Clear separation between collection repository and user workspace

**Why Not Symlinks:**
- Symlinks couple working state to the collection clone and complicate cross-platform behavior
- Local edits can unintentionally change the underlying repo or be blocked by permissions
- Harder to track which files have been customized

**Hash Tracking Overview:**

```bash
# On import:
cp "$source" "$dest"
echo "$(sha256sum "$dest" | awk '{print $1}')" > "$DR_CONFIG/.dr-hashes/$(basename "$dest").sha256"

# On update:
stored="$(cat "$DR_CONFIG/.dr-hashes/$(basename "$dest").sha256")"
current="$(sha256sum "$dest" | awk '{print $1}')"
[[ "$stored" == "$current" ]] && echo "unmodified" || echo "modified"
```

**Hash Store:**
- `.dr-hashes/` files are named after the destination file's basename
- Hashes represent the last-imported content state used for change detection

**Update Conflict Resolution:**
- **Unmodified** (hash matches): update-in-place or skip, with optional diff preview
- **Modified** (hash differs): choose keep, overwrite, diff, or backup+overwrite
- **New** (in collection, not imported): import, view, or skip

### 4. Documentation System
Integrates documentation at multiple levels:

```
Script Level                Collection Level
├── ### DOC sections       ├── README.md
├── .md documentation      ├── Category docs
└── Help generation        └── Usage examples
```

**Features:**
- Inline help with `### DOC` blocks
- Rich markdown documentation
- Automatic help generation
- Beautiful rendering with `glow` (if available)

### 5. Shell Integration
Provides seamless shell experience:

```
Shell Features
├── Tab completion (bash/zsh/fish)
├── PATH integration (~/.local/bin)
├── Exit code propagation
└── Environment variable passing
```

## Data Flow

### Script Creation Flow
```
User: dr add category/script-name
  ↓
1. Validate name and category
  ↓
2. Create directory structure
  ↓
3. Generate script template
  ↓
4. Create documentation template
  ↓
5. Open in $EDITOR
  ↓
6. Set executable permissions
```

### Collection Import Flow (v3.0.0)

```
User: dr -col add <repository-url>
  ↓
1. Resolve collection source
   - Read from ~/.local/share/dotrun/collections.conf or user-specified repository
  ↓
2. Sync collection clone
   - Clone or fetch into ~/.config/dotrun/collections/<name>/
   - Checkout requested version or default branch/tag
  ↓
3. Discover resources
   - Identify files under scripts/, aliases/, helpers/, configs/ within the collection clone
  ↓
4. Import with hash registration
   - Copy each selected resource into ~/.config/dotrun/<namespace>/
   - Compute SHA256 of the destination file
   - Write hash to ~/.config/dotrun/.dr-hashes/<basename>.sha256
  ↓
5. Record install/upgrade
   - Update ~/.local/share/dotrun/collections.conf with:
     name|repository|version|last_sync_timestamp
  ↓
6. Post-import verification
   - Validate resource visibility, permissions, and namespace collisions
```

**Update Behavior:**
- **Unmodified** (hash match): suggest update/diff/skip
- **Modified** (hash mismatch): suggest keep/overwrite/diff/backup
- **New** (in collection only): suggest import/view/skip

### Script Execution Flow
```
User: dr script-name args...
  ↓
1. Parse command line arguments
  ↓
2. Resolve script location
  ↓
3. Check script permissions
  ↓
4. Validate dependencies (if defined)
  ↓
5. Execute with arguments
  ↓
6. Propagate exit code
```

## Integration Points

### 1. Dotfile Manager Integration
DotRun integrates with existing dotfile managers:

**yadm Integration:**
```bash
# Initialize yadm tracking
dr yadm-init

# Result: ~/.config/dotrun becomes part of your dotfiles
yadm add ~/.config/dotrun
yadm commit -m "Add DotRun scripts"
```

**chezmoi Integration:**
```bash
# Add to chezmoi source
chezmoi add ~/.config/dotrun

# Template for team-specific scripts
{{ if eq .team "frontend" }}
dr import git@company.com/frontend-tools.git frontend
{{ end }}
```

### 2. CI/CD Integration
DotRun scripts integrate seamlessly with CI/CD pipelines:

```yaml
# GitHub Actions example
- name: Setup DotRun
  run: |
    curl -fsSL https://raw.githubusercontent.com/jvPalma/dotrun/master/install.sh | sh
    echo "$HOME/.local/bin" >> $GITHUB_PATH

- name: Import project tools
  run: dr import ${{ github.repository }}.git project

- name: Run deployment
  run: dr project/deploy staging
```

### 3. Container Integration
Scripts can run in containerized environments:

```bash
# Mount DotRun configuration
docker run -v ~/.config/dotrun:/dotrun:ro \
           -v $(pwd):/workspace \
           -w /workspace \
           ubuntu:latest \
           /dotrun/bin/build-script.sh
```

## Security Architecture

### 1. Execution Model
- Scripts run with user permissions (no privilege escalation)
- No setuid/setgid binaries
- Scripts can request elevated permissions explicitly

### 2. Collection Trust Model
```
Trust Levels
├── Personal Scripts (full trust)
├── Team Collections (team trust)
├── Public Collections (verify before use)
└── Unknown Collections (explicit approval)
```

### 3. Input Validation
- Script names validated against patterns
- Repository URLs validated before cloning
- File paths validated to prevent directory traversal

## Performance Characteristics

### Startup Performance
```
Cold start: ~50ms (script discovery + resolution)
Warm start: ~10ms (cached resolution)
Tab completion: ~100ms (full script enumeration)
```

### Scalability
- **Script capacity**: 1000+ scripts with minimal impact
- **Collection capacity**: 50+ collections efficiently managed
- **Memory usage**: ~5MB for typical usage
- **Disk usage**: Scales with number of scripts and collections

### Optimization Strategies
1. **Lazy loading**: Collections loaded only when accessed
2. **Caching**: Script locations cached for faster resolution
3. **Parallel operations**: Collection updates run in parallel
4. **Minimal dependencies**: Core functionality requires only bash

## Extension Points

### 1. Helper Libraries
Shared utilities in `~/.config/dotrun/helpers/`:
```bash
source "$DR_CONFIG/helpers/pkg.sh"    # Package validation
source "$DR_CONFIG/helpers/log.sh"    # Logging utilities
source "$DR_CONFIG/helpers/colors.sh" # Terminal colors
```

### 2. Plugin Architecture
While not formally plugins, scripts can extend DotRun:
```bash
# Collection management scripts
dr add collections/update-all
dr add collections/validate-structure

# Development workflow scripts  
dr add dev/create-feature-branch
dr add dev/run-pre-commit-checks
```

### 3. Custom Commands
Scripts can implement DotRun-like subcommands:
```bash
# dr project deploy staging --verbose
# Implemented as: ~/.config/dotrun/bin/project.sh
case "$1" in
    deploy) shift; deploy_command "$@" ;;
    test) shift; test_command "$@" ;;
    *) show_help ;;
esac
```

## Future Architecture Considerations

### Planned Enhancements
1. **Configuration management**: Global and per-collection config files
2. **Dependency graph**: Automatic dependency resolution between scripts
3. **Remote execution**: Execute scripts on remote machines
4. **Script marketplace**: Central repository of public collections

### Backward Compatibility
- Core directory structure will remain stable
- Script execution interface will maintain compatibility
- New features will be additive, not breaking

---

## Understanding the Design

DotRun's architecture reflects several key insights:

1. **Simplicity**: Uses standard Unix tools and patterns
2. **Transparency**: Everything is files and directories
3. **Composability**: Works with existing tools and workflows
4. **Collaboration**: Git-native sharing without complexity
5. **Performance**: Fast enough for interactive use

This design enables DotRun to serve both individual developers seeking better script organization and large teams needing sophisticated automation workflows.

---

*This architecture overview provides the foundation for understanding how DotRun works internally and how to extend it for your specific needs.*
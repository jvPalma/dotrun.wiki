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
```
~/.config/dotrun/
├── drun                      # Main CLI executable
├── bin/                      # Personal script storage
│   ├── category1/           
│   │   ├── script1.sh       # Executable scripts
│   │   └── script2.sh       
│   └── category2/           
├── docs/                     # Script documentation
│   ├── category1/           
│   │   ├── script1.md       # Markdown documentation
│   │   └── script2.md       
│   └── category2/           
├── collections/              # Imported team collections
│   ├── team-tools/          # Collection from team repository
│   ├── infra-tools/         # Infrastructure automation
│   └── project-scripts/     # Project-specific tools
├── helpers/                  # Shared utility libraries
│   ├── pkg.sh              # Package validation utilities
│   ├── log.sh              # Logging utilities
│   └── colors.sh           # Terminal color utilities
└── drun_completion.*        # Shell completion scripts
```

### Script Resolution Path
When you run `drun script-name`, DotRun searches in this order:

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
    A[drun script-name] --> B{Script exists?}
    B -->|No| C[Show error + suggestions]
    B -->|Yes| D[Check permissions]
    D -->|Denied| E[Show permission error]
    D -->|OK| F[Validate dependencies]
    F -->|Missing| G[Show dependency error]
    F -->|OK| H[Execute script]
    H --> I[Return exit code]
```

## Component Architecture

### 1. Core CLI (`drun`)
The main executable handles:
- Command parsing and routing
- Script discovery and resolution
- Error handling and user feedback
- Shell completion generation

**Key responsibilities:**
```bash
# Command routing
drun add script-name        → script_create()
drun edit script-name       → script_edit()
drun script-name           → script_execute()
drun collections list      → collections_list()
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
   Git repo        ~/.config/      drun collection/
   with scripts    dotrun/         script-name
                   collections/
```

**Capabilities:**
- Git repository cloning and updates
- Version management with tags/branches
- Dependency resolution between collections
- Conflict resolution for script names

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
User: drun add category/script-name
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

### Collection Import Flow
```
User: drun import repo.git collection-name
  ↓
1. Validate repository URL
  ↓
2. Clone to temporary location
  ↓
3. Validate collection structure
  ↓
4. Move to collections directory
  ↓
5. Register collection metadata
  ↓
6. Update script index
```

### Script Execution Flow
```
User: drun script-name args...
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
drun yadm-init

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
drun import git@company.com/frontend-tools.git frontend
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
  run: drun import ${{ github.repository }}.git project

- name: Run deployment
  run: drun project/deploy staging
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
source "$DRUN_CONFIG/helpers/pkg.sh"    # Package validation
source "$DRUN_CONFIG/helpers/log.sh"    # Logging utilities
source "$DRUN_CONFIG/helpers/colors.sh" # Terminal colors
```

### 2. Plugin Architecture
While not formally plugins, scripts can extend DotRun:
```bash
# Collection management scripts
drun add collections/update-all
drun add collections/validate-structure

# Development workflow scripts  
drun add dev/create-feature-branch
drun add dev/run-pre-commit-checks
```

### 3. Custom Commands
Scripts can implement DotRun-like subcommands:
```bash
# drun project deploy staging --verbose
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
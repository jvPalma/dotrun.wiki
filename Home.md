# Welcome to DotRun v3.1.0

**DotRun** transforms scattered scripts, complex commands, and tribal knowledge into a unified, searchable toolkit that works across all your projects.

**Stop hunting for commands. Start running them.**

---

## Quick Links

| New User?                                    | Need Help?                         | Want to Contribute?                                                                 |
| -------------------------------------------- | ---------------------------------- | ----------------------------------------------------------------------------------- |
| [Installation Guide](Installation-Guide)     | [FAQ](FAQ)                         | [Contributing](https://github.com/jvPalma/dotrun/blob/master/CONTRIBUTING.md)       |
| [Quick Start Tutorial](Quick-Start-Tutorial) | [Troubleshooting](Troubleshooting) | [Report a Bug](https://github.com/jvPalma/dotrun/issues/new?template=bug_report.md) |

---

## Getting Started

New to DotRun? Follow this path:

1. **[Installation Guide](Installation-Guide)** - One-command setup for Bash, Zsh, and Fish
2. **[Quick Start Tutorial](Quick-Start-Tutorial)** - Your first 5 minutes with DotRun
3. **[User Guide](User-Guide)** - Complete workflow and core commands

---

## Core Features

### Scripts

Create, organize, and run scripts from anywhere with `dr scriptname`.

- **[Script Management](Script-Management)** - Creating, organizing, and discovering scripts
- **[Documentation System](Documentation-System)** - Self-documenting scripts with `### DOC` markers

### Aliases & Configuration

File-based management for shell aliases and environment variables.

- **[Alias Management](Alias-Management)** - Group related aliases in organized files with load order control
- **[Configuration Management](Configuration-Management)** - Portable environment settings

### Collections

Share script libraries with your team while maintaining control over updates.

- **[Collection Management](Collection-Management-Advanced)** - SHA256 tracking, conflict resolution, and collection authoring
- **[Team Collaboration](Team-Collaboration-Best-Practices)** - Standards, naming conventions, and workflows

### Helper System

Modular code reuse with the `loadHelpers` system.

- **[Helper System](Helper-System)** - Pattern-based helper loading with 5-level specificity matching

---

## Quick Reference

| Action           | Scripts           | Aliases              | Configs              | Collections           |
| ---------------- | ----------------- | -------------------- | -------------------- | --------------------- |
| **Create/Edit**  | `dr set name`     | `dr -a name`         | `dr -c name`         | `dr -col add <url>`   |
| **List (short)** | `dr -l`           | `dr -a list`         | `dr -c list`         | `dr -col list`        |
| **List (long)**  | `dr -L`           | —                    | —                    | —                     |
| **Run**          | `dr name`         | _(auto-loaded)_      | _(auto-loaded)_      | _(scripts available)_ |
| **Help**         | `dr help name`    | `dr -a help name`    | `dr -c help name`    | —                     |
| **Move**         | `dr move old new` | `dr -a move old new` | `dr -c move old new` | —                     |
| **Remove**       | `dr rm name`      | `dr -a rm name`      | `dr -c rm name`      | `dr -col remove name` |

---

## What's New in v3.1.0

### ZSH Completion System Overhaul

- **Multi-color display** - Folders (yellow), scripts (cyan), commands (green), aliases (purple), configs (red)
- **Recursive search** - `dr pattern<TAB>` finds ALL matching scripts across nested folders
- **Full-path matching** - Search matches against entire paths, not just filenames
- **Lazy-loading** - Improved startup performance with on-demand loading

### Bash 3.x Compatibility

- **loadHelpers** now works on older macOS systems with Bash 3.2

### Performance

- **Debug logging removed** - No disk I/O during tab completion
- **Menu completion enforcement** - Consistent behavior across all completions

> **Upgrading from v3.0.0?** The upgrade is seamless - just reinstall or pull the latest version.

---

## Learning Paths

### For Individual Developers

1. [Installation](Installation-Guide) → [Quick Start](Quick-Start-Tutorial) → [User Guide](User-Guide)
2. [Script Management](Script-Management) → [Documentation System](Documentation-System)
3. [Helper System](Helper-System) for advanced modularity

### For Team Leads

1. [Team Collaboration Best Practices](Team-Collaboration-Best-Practices)
2. [Collection Management](Collection-Management-Advanced) → [CI/CD Integration](CI-CD-Integration)
3. Browse [Workflow Examples](Workflow-Recipes-Overview)

### For DevOps Engineers

1. [Configuration Management](Configuration-Management) → [Security Patterns](Security-Patterns)
2. [DevOps Pipeline Workflow](workflows/DevOps-Pipeline)
3. [Performance Optimization](Performance-Optimization)

---

## Reference & Support

- **[Quick Reference](Quick-Reference)** - Command cheat sheet
- **[API Reference](API-Reference)** - Complete command syntax
- **[FAQ](FAQ)** - Common questions and answers
- **[Troubleshooting](Troubleshooting)** - Solutions for common issues
- **[CHANGELOG](https://github.com/jvPalma/dotrun/blob/master/CHANGELOG.md)** - Version history

---

## Workflow Examples

Real-world workflow templates in the [workflows/](workflows/) directory:

| Workflow                                                        | Description                             |
| --------------------------------------------------------------- | --------------------------------------- |
| [DevOps Pipeline](workflows/DevOps-Pipeline)                    | CI/CD automation and infrastructure     |
| [Full Stack Development](workflows/Full-Stack-Development)      | Frontend, backend, and database scripts |
| [Data Science Team](workflows/Data-Science-Team)                | ML pipeline and data workflows          |
| [QA Automation](workflows/QA-Automation)                        | Testing and quality assurance           |
| [Startup Development](workflows/Startup-Development)            | Rapid prototyping and deployment        |
| [Team Onboarding](workflows/Team-Onboarding-Workflow)           | New member setup automation             |
| [Personal Development](workflows/Personal-Development-Workflow) | Individual productivity                 |

---

**Need help?** Check the [FAQ](FAQ) or [Troubleshooting](Troubleshooting), or [open an issue](https://github.com/jvPalma/dotrun/issues) on GitHub.

# Welcome to DotRun v3.0.0

**DotRun** is a unified script management system that transforms scattered shell scripts into a searchable, shareable toolkit.

📖 **[View README](../README.md)** | 💬 **[FAQ](FAQ.md)** | 🐛 **[Troubleshooting](Troubleshooting.md)** | 🚀 **[Quick Start](Quick-Start-Tutorial.md)**

---

## 🚀 Getting Started

New to DotRun? Start here:

- **[Installation Guide](Installation-Guide.md)** - One-command setup for Bash, Zsh, and Fish shells
- **[Quick Start Tutorial](Quick-Start-Tutorial.md)** - Your first 5 minutes with DotRun
- **[Migration from v2.x](Migration-v3.0.md)** - ⚡ Upgrade guide for v2.x users (breaking changes explained)
- **[User Guide](User-Guide.md)** - Complete workflow and core commands reference

---

## 📚 Core Features

Master the essentials:

### Scripts

- **[Script Management](Script-Management.md)** - Creating, organizing, and discovering scripts
- **[Script Development](Script-Development.md)** - Best practices for writing robust scripts
- **[Script Examples](Script-Examples.md)** - Real-world patterns and ready-to-use templates
- **[Documentation System](Documentation-System.md)** - Self-documenting scripts with DOC markers

### Aliases & Configuration (v3.0.0)

- **[Alias Management](Alias-Management.md)** - 🆕 File-based workflow with NN-category naming and load order control
- **[Configuration Management](Configuration-Management.md)** - 🆕 File-based configs for portable environment settings

### Collections

- **[Collection Management Advanced](Collection-Management-Advanced.md)** - 🆕 SHA256 tracking, conflict resolution, and collection authoring
- **[Team Collaboration](Team-Collaboration.md)** - Sharing collections with your team

---

## 🔧 Advanced Topics

For power users and developers:

- **[Helper System](Helper-System.md)** - 🆕 loadHelpers with 5-level specificity matching for modular scripts
- **[Developer Experience](Developer-Experience.md)** - 🆕 Zsh completion UX, editor integration, and productivity features
- **[Architecture Overview](Architecture-Overview.md)** - How DotRun works internally
- **[API Reference](API-Reference.md)** - Complete command reference and programmatic interfaces
- **[Advanced Script Patterns](Advanced-Script-Patterns.md)** - Complex patterns for advanced use cases
- **[Performance Optimization](Performance-Optimization.md)** - Tips for optimizing script performance
- **[Security Patterns](Security-Patterns.md)** - Security best practices for scripts

---

## 👥 Team Collaboration

Share workflows and collections with your team:

### Best Practices & Workflows

- **[Team Collaboration Best Practices](Team-Collaboration-Best-Practices.md)** - Standards, naming conventions, and review processes
- **[Team Workflows](Team-Workflows.md)** - Proven patterns for collaboration and maintenance
- **[CI/CD Integration](CI-CD-Integration.md)** - Integrate DotRun into your deployment pipelines

### Team Workflow Examples

Browse 8 real-world workflow templates in the **[workflows/](workflows/)** directory:

- **[DevOps Pipeline](workflows/DevOps-Pipeline.md)** - CI/CD automation and infrastructure management
- **[DevOps Team Workflow](workflows/DevOps-Team-Workflow.md)** - Complete DevOps team setup
- **[Data Science Team](workflows/Data-Science-Team.md)** - ML pipeline and data workflows
- **[Full Stack Development](workflows/Full-Stack-Development.md)** - Frontend, backend, and database scripts
- **[QA Automation](workflows/QA-Automation.md)** - Testing and quality assurance workflows
- **[Startup Development](workflows/Startup-Development.md)** - Rapid prototyping and deployment
- **[Team Onboarding](workflows/Team-Onboarding-Workflow.md)** - New team member setup automation
- **[Personal Development](workflows/Personal-Development-Workflow.md)** - Individual developer productivity

---

## 📖 Reference & Support

Quick answers and troubleshooting:

- **[FAQ](FAQ.md)** - 🆕 78 Q&A covering installation, v3.0.0 features, collections, and common issues
- **[Troubleshooting](Troubleshooting.md)** - Diagnostic steps and solutions for common problems
- **[Quick Reference](Quick-Reference.md)** - Command cheat sheet for quick lookups
- **[Best Practices](Best-Practices.md)** - General guidelines and recommendations
- **[CHANGELOG](../CHANGELOG.md)** - Version history and release notes

---

## 🆕 What's New in v3.0.0

Major features and breaking changes:

### File-Based Workflows

- **Alias Management** - Multiple `.aliases` files with NN-category naming for load order control
- **Configuration Management** - Multiple `.config` files replacing single-variable commands
- **Namespace Commands** - `-s`/`scripts`, `-a`/`aliases`, `-c`/`config`, `-col`/`collections` for organized management

### Helper System

- **loadHelpers** - Pattern-based helper loading with 5 specificity levels
- **Collection Scope** - Load all helpers from a collection with `@collection-name`
- **Security Features** - Path traversal prevention, circular dependency detection, de-duplication

### Collections Enhancement

- **SHA256 Tracking** - Detect local modifications to imported files
- **Conflict Resolution** - Interactive update workflow for modified files
- **Version Management** - Git tag synchronization with semantic versioning

### Developer Experience

- **Zsh Completion UX** - Color-coded hierarchical navigation with folder support
- **Namespace Organization** - Cleaner tab completion with management commands namespaced
- **Dual Interface** - Both flag (`-s`) and subcommand (`scripts`) styles supported

### Documentation

- **Migration Guide** - Complete v2.x → v3.0 upgrade path with mapping tables
- **Expanded FAQ** - 52 new Q&A entries covering v3.0.0 features
- **Helper System Docs** - Comprehensive loadHelpers documentation

👉 **[Read the Migration Guide](Migration-v3.0.md)** for detailed upgrade instructions and breaking changes.

---

## 🎯 Quick Paths by Role

### For Individual Developers

1. [Installation](Installation-Guide.md) → [Quick Start](Quick-Start-Tutorial.md) → [User Guide](User-Guide.md)
2. [Create Scripts](Script-Management.md) → [Best Practices](Script-Development.md) → [Examples](Script-Examples.md)
3. Browse [Advanced Patterns](Advanced-Script-Patterns.md) → Customize with [Helper System](Helper-System.md)

### For Team Leads

1. [Team Setup](Team-Collaboration-Best-Practices.md) → [Collections](Collection-Management-Advanced.md)
2. [Standards](Team-Workflows.md) → [CI/CD Integration](CI-CD-Integration.md)
3. Choose [Workflow Template](workflows/) → [Onboard Team](workflows/Team-Onboarding-Workflow.md)

### For DevOps Engineers

1. [Configuration](Configuration-Management.md) → [CI/CD](CI-CD-Integration.md) → [Security](Security-Patterns.md)
2. [DevOps Pipeline](workflows/DevOps-Pipeline.md) → [Performance](Performance-Optimization.md)
3. [Helper System](Helper-System.md) → [Advanced Patterns](Advanced-Script-Patterns.md)

---

## 📋 Additional Resources

### Integration Guides

- **[Dotfile Manager Integration](Dotfile-Manager-Integration.md)** - Use DotRun with existing dotfile managers
- **[Workflow Recipes](Workflow-Recipes.md)** - Common automation patterns and recipes
- **[Workflow Recipes Overview](Workflow-Recipes-Overview.md)** - Index of all available recipes

### Development Guides

- **[Script Development Best Practices](Script-Development-Best-Practices.md)** - Comprehensive development guidelines
- **[Script Development Guide](Script-Development-Guide.md)** - Step-by-step development workflow
- **[Advanced Usage](Advanced-Usage.md)** - Power user features and techniques
- **[Migration Guide](Migration-Guide.md)** - General migration patterns and strategies

---

## 🔍 Navigation Tips

- Each page has breadcrumbs and "Next Steps" sections
- Use the search function to find specific topics
- Cross-references link to related documentation
- The [API Reference](API-Reference.md) provides complete command syntax

---

**Need help?** Check the [FAQ](FAQ.md) or [Troubleshooting Guide](Troubleshooting.md), or [open an issue](https://github.com/jvPalma/dotrun/issues) on GitHub.

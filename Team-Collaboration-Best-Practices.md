# Team Collaboration Best Practices
**Skill Level: Intermediate**

Essential practices for successful team collaboration using DotRun collections and shared automation workflows.

## Collection Management Strategy

### Version Control Strategy
```bash
# Tag stable releases
git tag -a v1.0.0 -m "Stable release with core scripts"
git push origin v1.0.0

# Use semantic versioning
# v1.0.0 - Major release (breaking changes)
# v1.1.0 - Minor release (new features)
# v1.1.1 - Patch release (bug fixes)
```

### Collection Structure
```bash
# Standard collection layout
collection-repo/
├── .drun-collection.yml      # Collection metadata
├── README.md                 # Usage and setup instructions
├── bin/                      # Executable scripts
│   ├── category1/
│   ├── category2/
│   └── shared/
├── docs/                     # Comprehensive documentation
├── config/                   # Configuration templates
├── examples/                 # Usage examples
└── tests/                    # Script validation tests
```

### Collection Metadata
```yaml
# .drun-collection.yml
name: "team-tools"
description: "Development team automation tools"
author: "Development Team"
version: "1.2.0"
homepage: "https://github.com/team/tools"
dependencies:
  - git
  - docker
  - kubectl
optional_dependencies:
  - glow
  - jq
  - helm
categories:
  - git
  - docker
  - deployment
  - testing
supported_platforms:
  - linux
  - macos
maintainers:
  - "team-lead@company.com"
  - "devops@company.com"
```

## Team Adoption Strategy

### Gradual Rollout Process

#### Phase 1: Foundation (Week 1-2)
1. **Start Small**: Begin with 2-3 essential scripts
2. **Get Buy-in**: Demonstrate value with immediate pain points
3. **Document Everything**: Create clear setup instructions

```bash
# Initial essential scripts
drun add team/setup-dev-environment
drun add team/run-all-tests
drun add team/deploy-staging
```

#### Phase 2: Expansion (Week 3-4)
1. **Collect Feedback**: Gather team input on usefulness
2. **Add Value**: Address common team workflows
3. **Establish Patterns**: Create consistent naming conventions

```bash
# Expand with team-specific needs
drun add git/branch-cleanup
drun add docker/cleanup-containers
drun add monitoring/check-services
```

#### Phase 3: Standardization (Week 5-8)
1. **Create Guidelines**: Establish team conventions
2. **Training Sessions**: Conduct knowledge sharing
3. **Integration**: Integrate with existing tools

#### Phase 4: Optimization (Week 9+)
1. **Metrics**: Track usage and effectiveness
2. **Iterate**: Improve based on real usage patterns
3. **Scale**: Expand to other teams

### Training and Onboarding

#### New Team Member Onboarding Script
```bash
#!/usr/bin/env bash
### DOC
# Comprehensive onboarding script for new team members
# Sets up DotRun and imports all necessary collections
### DOC
set -euo pipefail

welcome_message() {
    echo "🎉 Welcome to the team!"
    echo "This script will set up your DotRun environment with our team tools."
    echo
}

verify_dotrun_installation() {
    if ! command -v drun >/dev/null 2>&1; then
        echo "📦 Installing DotRun..."
        curl -fsSL https://raw.githubusercontent.com/jvPalma/dotrun/master/install.sh | sh
        
        # Add to PATH for current session
        export PATH="$PATH:$HOME/.local/bin"
        
        echo "✅ DotRun installed successfully"
    else
        echo "✅ DotRun is already installed"
    fi
}

import_team_collections() {
    echo "📚 Importing team collections..."
    
    # Core team tools
    drun import git@github.com:company/core-tools.git core
    echo "✅ Imported core team tools"
    
    # Project-specific tools
    drun import git@github.com:company/project-tools.git project
    echo "✅ Imported project tools"
    
    # Development environment tools
    drun import git@github.com:company/dev-tools.git dev
    echo "✅ Imported development tools"
}

demonstrate_key_scripts() {
    echo "🚀 Let's try some key team scripts:"
    echo
    
    echo "1. Development environment setup:"
    echo "   drun dev/setup-environment"
    echo
    
    echo "2. Run all tests:"
    echo "   drun project/test-all"
    echo
    
    echo "3. Deploy to staging:"
    echo "   drun project/deploy-staging"
    echo
    
    echo "4. List all available scripts:"
    echo "   drun -L"
    echo
}

setup_shell_completion() {
    echo "🔧 Setting up shell completion..."
    
    local shell_name
    shell_name=$(basename "$SHELL")
    
    case "$shell_name" in
        bash)
            if ! grep -q "drun_completion.bash" ~/.bashrc; then
                echo 'source ~/.config/dotrun/drun_completion.bash' >> ~/.bashrc
                echo "✅ Added bash completion"
            fi
            ;;
        zsh)
            if ! grep -q "drun_completion.zsh" ~/.zshrc; then
                echo 'source ~/.config/dotrun/drun_completion.zsh' >> ~/.zshrc
                echo "✅ Added zsh completion"
            fi
            ;;
        fish)
            cp ~/.config/dotrun/drun_completion.fish ~/.config/fish/completions/drun.fish
            echo "✅ Added fish completion"
            ;;
    esac
}

show_team_conventions() {
    echo "📋 Team Conventions:"
    echo
    echo "🏷️  Naming:"
    echo "   - Use kebab-case for script names"
    echo "   - Prefix personal scripts with your initials"
    echo "   - Use descriptive category names"
    echo
    echo "📝 Documentation:"
    echo "   - Always include ### DOC sections"
    echo "   - Write clear usage examples"
    echo "   - Document any dependencies"
    echo
    echo "🔄 Workflow:"
    echo "   - Test scripts before sharing"
    echo "   - Get code review for shared scripts"
    echo "   - Update documentation when changing scripts"
    echo
    echo "🚀 Common Scripts:"
    echo "   - drun core/help-team        # Team help and resources"
    echo "   - drun dev/start-project     # Start development environment"
    echo "   - drun project/ci-local      # Run CI checks locally"
    echo
}

main() {
    welcome_message
    verify_dotrun_installation
    import_team_collections
    setup_shell_completion
    demonstrate_key_scripts
    show_team_conventions
    
    echo "🎊 Setup complete! Welcome to the team!"
    echo "💡 Pro tip: Run 'drun core/help-team' for team-specific help"
    echo "🔄 Please restart your shell or run 'source ~/.bashrc' to enable completion"
}

main "$@"
```

## Code Review for Scripts

### Review Checklist
- [ ] **Functionality**: Does the script work as intended?
- [ ] **Documentation**: Are `### DOC` sections complete and accurate?
- [ ] **Error Handling**: Proper error checking and user-friendly messages?
- [ ] **Security**: No hardcoded secrets or unsafe operations?
- [ ] **Dependencies**: All required tools documented and checked?
- [ ] **Testing**: Has the script been tested in clean environment?
- [ ] **Naming**: Follows team naming conventions?
- [ ] **Style**: Consistent with team coding standards?

### Review Process Script
```bash
#!/usr/bin/env bash
### DOC
# Script review automation tool
# Runs validation checks before script submission
### DOC
set -euo pipefail

run_shellcheck() {
    local script_file="$1"
    
    if command -v shellcheck >/dev/null; then
        echo "🔍 Running ShellCheck on $script_file..."
        if shellcheck "$script_file"; then
            echo "✅ ShellCheck passed"
            return 0
        else
            echo "❌ ShellCheck found issues"
            return 1
        fi
    else
        echo "⚠️  ShellCheck not available, skipping"
        return 0
    fi
}

check_documentation() {
    local script_file="$1"
    
    echo "📝 Checking documentation..."
    
    if grep -q "### DOC" "$script_file"; then
        echo "✅ DOC section found"
    else
        echo "❌ Missing ### DOC section"
        return 1
    fi
    
    if grep -q "Usage:" "$script_file"; then
        echo "✅ Usage documentation found"
    else
        echo "⚠️  Consider adding usage examples"
    fi
    
    return 0
}

test_script_execution() {
    local script_file="$1"
    
    echo "🧪 Testing script execution..."
    
    # Test help flag
    if "$script_file" --help >/dev/null 2>&1; then
        echo "✅ Help flag works"
    else
        echo "⚠️  No help flag support"
    fi
    
    # Test syntax
    if bash -n "$script_file"; then
        echo "✅ Syntax check passed"
    else
        echo "❌ Syntax errors found"
        return 1
    fi
    
    return 0
}

check_security() {
    local script_file="$1"
    
    echo "🔒 Security check..."
    
    # Check for hardcoded secrets
    if grep -i -E "(password|secret|key|token).*=" "$script_file" | grep -v "read -s"; then
        echo "⚠️  Potential hardcoded secrets found"
        echo "💡 Consider using environment variables or prompts"
    fi
    
    # Check for dangerous commands
    if grep -E "(rm -rf /|dd if=/dev|mkfs)" "$script_file"; then
        echo "⚠️  Potentially dangerous commands found"
        echo "💡 Ensure proper safeguards are in place"
    fi
    
    return 0
}

main() {
    local script_file="$1"
    
    if [[ ! -f "$script_file" ]]; then
        echo "❌ Script file not found: $script_file"
        exit 1
    fi
    
    echo "🔬 Reviewing script: $script_file"
    echo "================================"
    
    local checks_passed=0
    local total_checks=4
    
    if run_shellcheck "$script_file"; then
        ((checks_passed++))
    fi
    
    if check_documentation "$script_file"; then
        ((checks_passed++))
    fi
    
    if test_script_execution "$script_file"; then
        ((checks_passed++))
    fi
    
    if check_security "$script_file"; then
        ((checks_passed++))
    fi
    
    echo
    echo "📊 Review Summary: $checks_passed/$total_checks checks passed"
    
    if [[ $checks_passed -eq $total_checks ]]; then
        echo "✅ Script ready for team submission!"
        exit 0
    else
        echo "⚠️  Please address the issues above before submission"
        exit 1
    fi
}

main "$@"
```

## Communication and Documentation

### Team Communication Guidelines

#### Regular Updates
- Weekly team sync on script updates
- Monthly review of collection usage
- Quarterly planning for new automation needs

#### Documentation Standards
- **README**: Clear setup and usage instructions
- **Examples**: Working code examples for each major script
- **Conventions**: Team-specific naming and organization rules
- **Troubleshooting**: Common issues and solutions
- **Changelog**: Track what's new in each version

#### Change Management
```bash
#!/usr/bin/env bash
### DOC
# Team notification script for collection updates
### DOC
set -euo pipefail

notify_team() {
    local change_type="$1"
    local script_name="$2"
    local description="$3"
    
    local message="🔄 Team Collection Update
    
Type: $change_type
Script: $script_name
Description: $description
Updated by: $(git config user.name)
Time: $(date)

To update your local collection:
drun collections update team-tools

Questions? Check #dev-tools or ask @devops-team"
    
    # Send to Slack (if configured)
    if [[ -n "${SLACK_WEBHOOK:-}" ]]; then
        curl -X POST -H 'Content-type: application/json' \
            --data "{\"text\":\"$message\"}" \
            "$SLACK_WEBHOOK"
    fi
    
    # Send email (if configured)
    if command -v mail >/dev/null; then
        echo "$message" | mail -s "DotRun Collection Update" team@company.com
    fi
    
    echo "✅ Team notified of changes"
}

main() {
    local change_type="$1"
    local script_name="$2"
    local description="$3"
    
    notify_team "$change_type" "$script_name" "$description"
}

main "$@"
```

## Conflict Resolution

### Naming Conflicts
```bash
# Handle script naming conflicts
# 1. Use namespacing by author
drun add jsmith/deploy-tool    # Personal script
drun add team/deploy-tool      # Team script

# 2. Use descriptive prefixes
drun add git/advanced-merge    # vs simple-merge
drun add docker/build-multi    # vs build-simple

# 3. Version in name if needed
drun add utils/backup-v2       # When replacing old version
```

### Script Conflicts
- Use team discussion for resolving conflicts
- Consider merging similar scripts
- Archive deprecated scripts instead of deleting
- Document decision-making process

### Access Control
```bash
# Different access levels for collections
# 1. Personal collections (private)
drun import git@github.com:user/personal.git personal

# 2. Team collections (team access)
drun import git@github.com:team/tools.git team

# 3. Organization collections (org-wide)
drun import git@github.com:org/standards.git org
```

## Metrics and Improvement

### Usage Tracking
```bash
#!/usr/bin/env bash
### DOC
# Track script usage for team insights
### DOC
set -euo pipefail

log_usage() {
    local script_name="$1"
    local user="${USER:-unknown}"
    local timestamp=$(date -u +%Y-%m-%dT%H:%M:%SZ)
    
    # Log to central location (if configured)
    if [[ -n "${USAGE_LOG_URL:-}" ]]; then
        curl -X POST "$USAGE_LOG_URL" \
            -H "Content-Type: application/json" \
            -d "{\"script\":\"$script_name\",\"user\":\"$user\",\"timestamp\":\"$timestamp\"}"
    fi
    
    # Local logging
    echo "$timestamp,$user,$script_name" >> "$DRUN_CONFIG/usage.log"
}

generate_usage_report() {
    local log_file="$DRUN_CONFIG/usage.log"
    
    if [[ ! -f "$log_file" ]]; then
        echo "No usage data available"
        return
    fi
    
    echo "📊 Script Usage Report"
    echo "====================="
    echo
    echo "Most used scripts:"
    awk -F',' '{print $3}' "$log_file" | sort | uniq -c | sort -nr | head -10
    echo
    echo "Usage by user:"
    awk -F',' '{print $2}' "$log_file" | sort | uniq -c | sort -nr
}

main() {
    case "${1:-}" in
        log)
            log_usage "$2"
            ;;
        report)
            generate_usage_report
            ;;
        *)
            echo "Usage: drun usage-tracker <log|report> [script-name]"
            exit 1
            ;;
    esac
}

main "$@"
```

## Next Steps

- **[Collection Organization Guide](Collection-Organization-Guide)** - Structuring collections effectively
- **[Security Patterns](Security-Patterns)** - Team security practices
- **[Performance Optimization](Performance-Optimization)** - Optimizing team workflows

---

*Effective team collaboration with DotRun requires clear processes, good communication, and continuous improvement based on team feedback.*
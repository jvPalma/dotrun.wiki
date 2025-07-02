# Advanced Collection Management
**Skill Level: Intermediate to Advanced**

Master advanced collection management techniques for complex organizational structures and sophisticated automation workflows.

## Hierarchical Collections

Organize collections in hierarchies for large organizations:

```bash
# Enterprise collection structure
enterprise/
├── infrastructure/          # Shared infrastructure tools
├── security/               # Security and compliance tools
├── teams/
│   ├── frontend/           # Frontend team tools
│   ├── backend/            # Backend team tools
│   ├── data/              # Data team tools
│   └── qa/                # QA team tools
└── projects/
    ├── project-a/         # Project-specific tools
    └── project-b/
```

### Setting Up Hierarchical Collections

```bash
# Import base infrastructure collection
drun import git@company.com/infrastructure.git infra

# Import team-specific collections
drun import git@company.com/frontend-tools.git frontend
drun import git@company.com/backend-tools.git backend
drun import git@company.com/qa-tools.git qa

# Import project-specific collections
drun import git@company.com/project-a-tools.git project-a
drun import git@company.com/project-b-tools.git project-b

# List all collections
drun collections list
```

## Collection Dependencies

Create collections that depend on other collections:

### Collection Metadata with Dependencies

```yaml
# .drun-collection.yml
name: "frontend-tools"
description: "Frontend development tools"
author: "Frontend Team"
version: "2.0.0"
homepage: "https://github.com/team/frontend-tools"

# Collection dependencies
collection_dependencies:
  - name: "infrastructure"
    version: ">=1.0.0"
    repository: "git@company.com/infrastructure.git"
    required: true
  - name: "security"
    version: ">=0.5.0"
    repository: "git@company.com/security.git"
    required: true
  - name: "monitoring"
    version: ">=0.3.0"
    repository: "git@company.com/monitoring.git"
    required: false

# System dependencies
dependencies:
  - node
  - npm
  - docker
  - kubectl

optional_dependencies:
  - glow
  - jq
  - helm

categories:
  - react
  - build
  - testing
  - deployment

supported_platforms:
  - linux
  - macos

# Team information
maintainers:
  - "frontend-team@company.com"
  - "devops@company.com"

# Usage instructions
usage_notes: |
  This collection provides frontend development and deployment tools.
  Requires infrastructure collection for shared utilities.
  
  Quick start:
    drun frontend/setup-environment
    drun frontend/start-dev-server
```

### Dynamic Collection Loading

Scripts that automatically import required collections:

```bash
#!/usr/bin/env bash
### DOC
# Auto-import required collections for project setup
### DOC
set -euo pipefail

ensure_collection() {
    local collection_name="$1"
    local repository="$2"
    local version="${3:-latest}"
    
    if ! drun collections list | grep -q "$collection_name"; then
        echo "📦 Importing required collection: $collection_name"
        if [[ "$version" != "latest" ]]; then
            # Clone specific version/tag
            git clone --branch "$version" "$repository" "/tmp/$collection_name"
            drun import "/tmp/$collection_name" "$collection_name"
            rm -rf "/tmp/$collection_name"
        else
            drun import "$repository" "$collection_name"
        fi
    else
        echo "✅ Collection already available: $collection_name"
        
        # Check version if specified
        if [[ "$version" != "latest" ]]; then
            local current_version
            current_version=$(drun collections info "$collection_name" | grep "Version:" | awk '{print $2}')
            if [[ "$current_version" != "$version" ]]; then
                echo "⚠️  Warning: $collection_name version mismatch (current: $current_version, required: $version)"
            fi
        fi
    fi
}

load_dependencies_from_config() {
    local config_file=".drun-project.yml"
    
    if [[ ! -f "$config_file" ]]; then
        echo "❌ Project configuration not found: $config_file"
        exit 1
    fi
    
    echo "📋 Loading dependencies from $config_file..."
    
    # Parse YAML and import collections
    while IFS= read -r line; do
        if [[ "$line" =~ ^[[:space:]]*-[[:space:]]*name:[[:space:]]*\"(.*)\" ]]; then
            local name="${BASH_REMATCH[1]}"
            local repo=$(yq eval ".collection_dependencies[] | select(.name == \"$name\") | .repository" "$config_file")
            local version=$(yq eval ".collection_dependencies[] | select(.name == \"$name\") | .version" "$config_file")
            
            ensure_collection "$name" "$repo" "$version"
        fi
    done < <(yq eval '.collection_dependencies[] | .name' "$config_file")
}

setup_project_type() {
    local project_type="${1:-fullstack}"
    
    echo "🏗️  Setting up project type: $project_type"
    
    case "$project_type" in
        fullstack)
            ensure_collection "infrastructure" "git@company.com/infrastructure.git"
            ensure_collection "frontend" "git@company.com/frontend-tools.git"
            ensure_collection "backend" "git@company.com/backend-tools.git"
            ensure_collection "database" "git@company.com/database-tools.git"
            ;;
        microservices)
            ensure_collection "infrastructure" "git@company.com/infrastructure.git"
            ensure_collection "kubernetes" "git@company.com/k8s-tools.git"
            ensure_collection "monitoring" "git@company.com/monitoring-tools.git"
            ensure_collection "security" "git@company.com/security-tools.git"
            ;;
        data-science)
            ensure_collection "infrastructure" "git@company.com/infrastructure.git"
            ensure_collection "ml-tools" "git@company.com/ml-tools.git"
            ensure_collection "data-processing" "git@company.com/data-tools.git"
            ensure_collection "jupyter" "git@company.com/jupyter-tools.git"
            ;;
        mobile)
            ensure_collection "infrastructure" "git@company.com/infrastructure.git"
            ensure_collection "mobile-ios" "git@company.com/ios-tools.git"
            ensure_collection "mobile-android" "git@company.com/android-tools.git"
            ensure_collection "mobile-common" "git@company.com/mobile-common.git"
            ;;
        *)
            echo "❌ Unknown project type: $project_type"
            echo "Available types: fullstack, microservices, data-science, mobile"
            exit 1
            ;;
    esac
    
    echo "✅ All required collections imported for $project_type project"
}

main() {
    local action="$1"
    
    case "$action" in
        auto-setup)
            if [[ -f ".drun-project.yml" ]]; then
                load_dependencies_from_config
            else
                setup_project_type "${2:-fullstack}"
            fi
            ;;
        setup-type)
            setup_project_type "${2:-fullstack}"
            ;;
        ensure)
            ensure_collection "$2" "$3" "${4:-latest}"
            ;;
        *)
            echo "Usage: drun collection-manager <auto-setup|setup-type|ensure> [args...]"
            echo "  auto-setup                    - Load from .drun-project.yml or default"
            echo "  setup-type <type>            - Setup specific project type"
            echo "  ensure <name> <repo> [ver]   - Ensure specific collection"
            exit 1
            ;;
    esac
}

main "$@"
```

## Collection Versioning and Updates

### Version Management Script

```bash
#!/usr/bin/env bash
### DOC
# Collection version management and updates
### DOC
set -euo pipefail

list_collection_versions() {
    local collection_name="$1"
    local collection_path="$DRUN_CONFIG/collections/$collection_name"
    
    if [[ ! -d "$collection_path" ]]; then
        echo "❌ Collection not found: $collection_name"
        exit 1
    fi
    
    echo "📋 Available versions for $collection_name:"
    
    cd "$collection_path"
    if git tag -l | grep -E '^v[0-9]+\.[0-9]+\.[0-9]+$' | sort -V; then
        echo
        echo "Current version: $(git describe --tags --abbrev=0 2>/dev/null || echo 'untagged')"
        echo "Current branch: $(git branch --show-current)"
    else
        echo "No semantic version tags found"
    fi
}

update_collection() {
    local collection_name="$1"
    local target_version="${2:-latest}"
    local collection_path="$DRUN_CONFIG/collections/$collection_name"
    
    if [[ ! -d "$collection_path" ]]; then
        echo "❌ Collection not found: $collection_name"
        exit 1
    fi
    
    echo "🔄 Updating $collection_name to $target_version..."
    
    cd "$collection_path"
    
    # Backup current state
    local backup_branch="backup-$(date +%Y%m%d-%H%M%S)"
    git checkout -b "$backup_branch" >/dev/null 2>&1 || true
    git checkout main >/dev/null 2>&1 || git checkout master >/dev/null 2>&1
    
    # Fetch latest changes
    git fetch --all --tags
    
    if [[ "$target_version" == "latest" ]]; then
        # Update to latest commit on main/master
        git pull origin main >/dev/null 2>&1 || git pull origin master >/dev/null 2>&1
        echo "✅ Updated to latest commit"
    else
        # Update to specific version tag
        if git tag | grep -q "^$target_version$"; then
            git checkout "$target_version"
            echo "✅ Updated to version $target_version"
        else
            echo "❌ Version $target_version not found"
            git checkout main >/dev/null 2>&1 || git checkout master >/dev/null 2>&1
            git branch -D "$backup_branch" >/dev/null 2>&1 || true
            exit 1
        fi
    fi
    
    # Validate collection after update
    if drun collections validate "$collection_name"; then
        git branch -D "$backup_branch" >/dev/null 2>&1 || true
        echo "✅ Collection $collection_name updated successfully"
    else
        echo "❌ Collection validation failed, rolling back..."
        git checkout "$backup_branch"
        git checkout main >/dev/null 2>&1 || git checkout master >/dev/null 2>&1
        git reset --hard "$backup_branch"
        git branch -D "$backup_branch" >/dev/null 2>&1 || true
        exit 1
    fi
}

check_updates() {
    echo "🔍 Checking for collection updates..."
    
    local collections
    collections=$(drun collections list | awk '{print $1}')
    
    while IFS= read -r collection; do
        [[ -z "$collection" ]] && continue
        
        local collection_path="$DRUN_CONFIG/collections/$collection"
        if [[ -d "$collection_path" ]]; then
            cd "$collection_path"
            
            git fetch origin >/dev/null 2>&1
            local local_commit=$(git rev-parse HEAD)
            local remote_commit=$(git rev-parse origin/main 2>/dev/null || git rev-parse origin/master 2>/dev/null)
            
            if [[ "$local_commit" != "$remote_commit" ]]; then
                echo "🔄 Updates available for $collection"
                local commits_behind=$(git rev-list --count HEAD..origin/main 2>/dev/null || git rev-list --count HEAD..origin/master 2>/dev/null)
                echo "   $commits_behind commits behind"
            else
                echo "✅ $collection is up to date"
            fi
        fi
    done <<< "$collections"
}

bulk_update() {
    local target_version="${1:-latest}"
    
    echo "🔄 Bulk updating all collections to $target_version..."
    
    local collections
    collections=$(drun collections list | awk '{print $1}')
    
    local success_count=0
    local total_count=0
    
    while IFS= read -r collection; do
        [[ -z "$collection" ]] && continue
        
        ((total_count++))
        echo
        echo "📦 Updating $collection..."
        
        if update_collection "$collection" "$target_version"; then
            ((success_count++))
        else
            echo "❌ Failed to update $collection"
        fi
    done <<< "$collections"
    
    echo
    echo "📊 Update Summary:"
    echo "   Successfully updated: $success_count/$total_count collections"
    
    if [[ $success_count -eq $total_count ]]; then
        echo "✅ All collections updated successfully"
    else
        echo "⚠️  Some collections failed to update"
        exit 1
    fi
}

main() {
    local action="$1"
    
    case "$action" in
        list-versions)
            list_collection_versions "$2"
            ;;
        update)
            update_collection "$2" "${3:-latest}"
            ;;
        check-updates)
            check_updates
            ;;
        bulk-update)
            bulk_update "${2:-latest}"
            ;;
        *)
            echo "Usage: drun collection-updater <command> [args...]"
            echo
            echo "Commands:"
            echo "  list-versions <collection>     - List available versions"
            echo "  update <collection> [version]  - Update to specific version"
            echo "  check-updates                  - Check for available updates"
            echo "  bulk-update [version]          - Update all collections"
            exit 1
            ;;
    esac
}

main "$@"
```

## Collection Validation and Testing

### Collection Validation Script

```bash
#!/usr/bin/env bash
### DOC
# Validate collection structure and integrity
### DOC
set -euo pipefail

validate_collection_structure() {
    local collection_name="$1"
    local collection_path="$DRUN_CONFIG/collections/$collection_name"
    
    echo "🔍 Validating structure for $collection_name..."
    
    local errors=0
    
    # Check if collection directory exists
    if [[ ! -d "$collection_path" ]]; then
        echo "❌ Collection directory not found: $collection_path"
        return 1
    fi
    
    # Check for required files
    local required_files=(".drun-collection.yml" "README.md")
    for file in "${required_files[@]}"; do
        if [[ ! -f "$collection_path/$file" ]]; then
            echo "❌ Missing required file: $file"
            ((errors++))
        else
            echo "✅ Found: $file"
        fi
    done
    
    # Check bin directory structure
    if [[ -d "$collection_path/bin" ]]; then
        echo "✅ Found: bin/ directory"
        
        # Validate script files
        local script_count=0
        while IFS= read -r -d '' script_file; do
            ((script_count++))
            
            # Check if file is executable
            if [[ ! -x "$script_file" ]]; then
                echo "⚠️  Script not executable: $(basename "$script_file")"
                ((errors++))
            fi
            
            # Check for DOC sections
            if ! grep -q "### DOC" "$script_file"; then
                echo "⚠️  Missing DOC section: $(basename "$script_file")"
            fi
        done < <(find "$collection_path/bin" -name "*.sh" -print0)
        
        echo "📊 Found $script_count scripts"
    else
        echo "⚠️  No bin/ directory found"
    fi
    
    # Validate metadata
    if [[ -f "$collection_path/.drun-collection.yml" ]]; then
        if ! yq eval '.' "$collection_path/.drun-collection.yml" >/dev/null 2>&1; then
            echo "❌ Invalid YAML in .drun-collection.yml"
            ((errors++))
        fi
    fi
    
    return $errors
}

test_collection_scripts() {
    local collection_name="$1"
    local collection_path="$DRUN_CONFIG/collections/$collection_name"
    
    echo "🧪 Testing scripts in $collection_name..."
    
    local test_failures=0
    local test_count=0
    
    if [[ -d "$collection_path/bin" ]]; then
        while IFS= read -r -d '' script_file; do
            ((test_count++))
            local script_name
            script_name=$(basename "$script_file" .sh)
            
            echo "Testing: $collection_name/$script_name"
            
            # Syntax check
            if ! bash -n "$script_file"; then
                echo "❌ Syntax error in: $script_name"
                ((test_failures++))
                continue
            fi
            
            # ShellCheck if available
            if command -v shellcheck >/dev/null; then
                if ! shellcheck "$script_file"; then
                    echo "⚠️  ShellCheck warnings in: $script_name"
                fi
            fi
            
            # Test help functionality
            if "$script_file" --help >/dev/null 2>&1; then
                echo "✅ Help works: $script_name"
            else
                echo "⚠️  No help available: $script_name"
            fi
            
        done < <(find "$collection_path/bin" -name "*.sh" -print0)
    fi
    
    echo "📊 Tested $test_count scripts, $test_failures failures"
    return $test_failures
}

security_scan_collection() {
    local collection_name="$1"
    local collection_path="$DRUN_CONFIG/collections/$collection_name"
    
    echo "🔒 Security scanning $collection_name..."
    
    local security_issues=0
    
    # Check for hardcoded secrets
    if grep -r -i -E "(password|secret|key|token).*=" "$collection_path/bin/" 2>/dev/null; then
        echo "⚠️  Potential hardcoded secrets found"
        ((security_issues++))
    fi
    
    # Check for dangerous commands
    if grep -r -E "(rm -rf /|dd if=|mkfs|fdisk)" "$collection_path/bin/" 2>/dev/null; then
        echo "⚠️  Potentially dangerous commands found"
        ((security_issues++))
    fi
    
    # Check file permissions
    while IFS= read -r -d '' file; do
        local perms
        perms=$(stat -c "%a" "$file")
        if [[ "$perms" == "777" ]]; then
            echo "⚠️  Overly permissive file: $file"
            ((security_issues++))
        fi
    done < <(find "$collection_path" -type f -print0)
    
    if [[ $security_issues -eq 0 ]]; then
        echo "✅ No security issues found"
    else
        echo "⚠️  $security_issues potential security issues found"
    fi
    
    return $security_issues
}

main() {
    local action="$1"
    local collection_name="${2:-}"
    
    case "$action" in
        structure)
            if [[ -z "$collection_name" ]]; then
                echo "❌ Collection name required"
                exit 1
            fi
            validate_collection_structure "$collection_name"
            ;;
        scripts)
            if [[ -z "$collection_name" ]]; then
                echo "❌ Collection name required"
                exit 1
            fi
            test_collection_scripts "$collection_name"
            ;;
        security)
            if [[ -z "$collection_name" ]]; then
                echo "❌ Collection name required"
                exit 1
            fi
            security_scan_collection "$collection_name"
            ;;
        all)
            if [[ -z "$collection_name" ]]; then
                echo "❌ Collection name required"
                exit 1
            fi
            local total_errors=0
            validate_collection_structure "$collection_name" || ((total_errors++))
            test_collection_scripts "$collection_name" || ((total_errors++))
            security_scan_collection "$collection_name" || ((total_errors++))
            
            if [[ $total_errors -eq 0 ]]; then
                echo "✅ All validation checks passed"
            else
                echo "❌ Validation completed with $total_errors errors/warnings"
                exit 1
            fi
            ;;
        *)
            echo "Usage: drun collection-validator <structure|scripts|security|all> <collection-name>"
            exit 1
            ;;
    esac
}

main "$@"
```

## Next Steps

- **[Performance Optimization](Performance-Optimization)** - Optimize collection and script performance
- **[Security Patterns](Security-Patterns)** - Advanced security practices
- **[Monitoring Integration](Monitoring-Integration)** - Collection usage monitoring

---

*Advanced collection management enables scalable automation across large organizations and complex projects.*
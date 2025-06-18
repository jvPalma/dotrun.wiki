# Script Examples

This page showcases real-world DotRun scripts with complete implementations, demonstrating best practices and common patterns.

## 📖 Table of Contents

- [Git Workflow Scripts](#git-workflow-scripts)
- [Development Environment Scripts](#development-environment-scripts)
- [Deployment & DevOps Scripts](#deployment--devops-scripts)
- [System Administration Scripts](#system-administration-scripts)
- [Project Management Scripts](#project-management-scripts)
- [Documentation & Reporting Scripts](#documentation--reporting-scripts)

---

## Git Workflow Scripts

### 1. Branch Cleanup Tool

**File**: `bin/git/branch-cleanup.sh`

```bash
#!/usr/bin/env bash
### DOC
# Interactive git branch cleanup with merge detection
# Safely removes merged branches with confirmation prompts
# Features color-coded status indicators and branch restoration
### DOC
set -euo pipefail

source "$DRUN_CONFIG/helpers/git.sh"
source "$DRUN_CONFIG/helpers/pkg.sh"

# Validate dependencies
validatePkg git

main() {
    cd_repo_root
    
    local current_branch
    current_branch=$(git_current_branch)
    
    local default_branch
    default_branch=$(git_default_branch)
    
    echo "🌳 Git Branch Cleanup Tool"
    echo "Current: $current_branch | Default: $default_branch"
    echo
    
    # Get all local branches except current and default
    local branches
    mapfile -t branches < <(git branch --format='%(refname:short)' | 
                           grep -v "^$current_branch$" | 
                           grep -v "^$default_branch$")
    
    if [[ ${#branches[@]} -eq 0 ]]; then
        echo "✅ No branches to clean up!"
        return 0
    fi
    
    echo "📋 Available branches:"
    for i in "${!branches[@]}"; do
        local branch="${branches[$i]}"
        local status="🔄"
        
        # Check if branch is merged
        if git merge-base --is-ancestor "$branch" "$default_branch" 2>/dev/null; then
            status="✅ merged"
        else
            status="⚠️  not merged"
        fi
        
        printf "%2d) %-20s %s\n" $((i+1)) "$branch" "$status"
    done
    
    echo
    echo "Commands: [number] select, [a]ll merged, [q]uit"
    
    while true; do
        read -r -p "Choice: " choice
        
        case "$choice" in
            q|quit|exit)
                echo "👋 Exiting cleanup"
                break
                ;;
            a|all)
                delete_merged_branches "${branches[@]}"
                break
                ;;
            [0-9]*)
                if [[ "$choice" -ge 1 && "$choice" -le ${#branches[@]} ]]; then
                    local selected_branch="${branches[$((choice-1))]}"
                    delete_single_branch "$selected_branch"
                else
                    echo "❌ Invalid selection: $choice"
                fi
                ;;
            *)
                echo "❌ Invalid input: $choice"
                ;;
        esac
    done
}

delete_merged_branches() {
    local branches=("$@")
    local merged_count=0
    
    for branch in "${branches[@]}"; do
        if git merge-base --is-ancestor "$branch" "$(git_default_branch)" 2>/dev/null; then
            echo "🗑️  Deleting merged branch: $branch"
            git branch -d "$branch"
            ((merged_count++))
        fi
    done
    
    echo "✅ Deleted $merged_count merged branches"
}

delete_single_branch() {
    local branch="$1"
    local default_branch
    default_branch=$(git_default_branch)
    
    echo "🔍 Analyzing branch: $branch"
    
    if git merge-base --is-ancestor "$branch" "$default_branch" 2>/dev/null; then
        echo "✅ Branch is merged into $default_branch"
        read -r -p "Delete $branch? [y/N]: " confirm
        if [[ "$confirm" =~ ^[Yy]$ ]]; then
            git branch -d "$branch"
            echo "🗑️  Deleted: $branch"
        fi
    else
        echo "⚠️  Branch is NOT merged into $default_branch"
        read -r -p "Force delete $branch? [y/N]: " confirm
        if [[ "$confirm" =~ ^[Yy]$ ]]; then
            git branch -D "$branch"
            echo "💥 Force deleted: $branch"
        fi
    fi
}

main "$@"
```

### 2. Smart Commit Tool

**File**: `bin/git/smart-commit.sh`

```bash
#!/usr/bin/env bash
### DOC
# AI-enhanced git commit with automatic message generation
# Analyzes staged changes and suggests conventional commit messages
### DOC
set -euo pipefail

source "$DRUN_CONFIG/helpers/git.sh"
source "$DRUN_CONFIG/helpers/pkg.sh"

validatePkg git

main() {
    cd_repo_root
    
    # Check for staged changes
    if ! git diff --cached --quiet; then
        echo "📝 Analyzing staged changes..."
        
        # Get changed files
        local changed_files
        mapfile -t changed_files < <(git diff --cached --name-only)
        
        # Analyze change types
        local has_new_files has_modified_files has_deleted_files
        has_new_files=$(git diff --cached --diff-filter=A --name-only | wc -l)
        has_modified_files=$(git diff --cached --diff-filter=M --name-only | wc -l)
        has_deleted_files=$(git diff --cached --diff-filter=D --name-only | wc -l)
        
        # Suggest commit type
        local commit_type="feat"
        if [[ $has_new_files -gt 0 && $has_modified_files -eq 0 ]]; then
            commit_type="feat"
        elif [[ $has_modified_files -gt 0 && $has_new_files -eq 0 ]]; then
            commit_type="fix"
        elif [[ $has_deleted_files -gt 0 ]]; then
            commit_type="refactor"
        fi
        
        # Generate suggested message
        local scope=""
        if [[ ${#changed_files[@]} -eq 1 ]]; then
            scope=$(dirname "${changed_files[0]}" | sed 's/.*\///')
        fi
        
        local suggested_message="$commit_type"
        if [[ -n "$scope" && "$scope" != "." ]]; then
            suggested_message="$commit_type($scope)"
        fi
        
        echo "💡 Suggested commit type: $suggested_message"
        echo "📁 Changed files (${#changed_files[@]}):"
        printf "   %s\n" "${changed_files[@]}"
        echo
        
        read -r -p "Commit message: " message
        
        if [[ -n "$message" ]]; then
            git commit -m "$message"
            echo "✅ Committed successfully!"
        else
            echo "❌ Empty message, commit cancelled"
        fi
    else
        echo "⚠️  No staged changes to commit"
        echo "💡 Tip: Use 'git add' to stage changes first"
    fi
}

main "$@"
```

---

## Development Environment Scripts

### 3. Project Setup Tool

**File**: `bin/project/new-project.sh`

```bash
#!/usr/bin/env bash
### DOC
# Interactive project initialization with multiple template options
# Supports React, Node.js, Python, and custom project types
### DOC
set -euo pipefail

source "$DRUN_CONFIG/helpers/pkg.sh"

main() {
    local project_name="$1"
    local project_type="${2:-}"
    
    if [[ -z "$project_name" ]]; then
        echo "Usage: drun new-project <project-name> [type]"
        echo "Types: react, node, python, go, rust"
        exit 1
    fi
    
    if [[ -d "$project_name" ]]; then
        echo "❌ Directory '$project_name' already exists"
        exit 1
    fi
    
    # Interactive type selection if not provided
    if [[ -z "$project_type" ]]; then
        echo "🚀 Project Setup Wizard"
        echo
        echo "Select project type:"
        echo "1) React + TypeScript"
        echo "2) Node.js + Express"  
        echo "3) Python + Flask"
        echo "4) Go + Gin"
        echo "5) Rust + Actix"
        echo "6) Custom/Empty"
        
        read -r -p "Choice [1-6]: " choice
        
        case "$choice" in
            1) project_type="react" ;;
            2) project_type="node" ;;
            3) project_type="python" ;;
            4) project_type="go" ;;
            5) project_type="rust" ;;
            6) project_type="custom" ;;
            *) echo "❌ Invalid choice"; exit 1 ;;
        esac
    fi
    
    echo "📁 Creating project: $project_name ($project_type)"
    mkdir -p "$project_name"
    cd "$project_name"
    
    # Initialize git
    git init
    
    case "$project_type" in
        react)
            setup_react_project "$project_name"
            ;;
        node)
            setup_node_project "$project_name"
            ;;
        python)
            setup_python_project "$project_name"
            ;;
        go)
            setup_go_project "$project_name"
            ;;
        rust)
            setup_rust_project "$project_name"
            ;;
        custom)
            setup_custom_project "$project_name"
            ;;
    esac
    
    echo "✅ Project '$project_name' created successfully!"
    echo "📂 Location: $(pwd)"
    echo "🚀 Next steps:"
    echo "   cd $project_name"
    
    case "$project_type" in
        react|node) echo "   npm install && npm start" ;;
        python) echo "   python -m venv venv && source venv/bin/activate" ;;
        go) echo "   go mod tidy && go run main.go" ;;
        rust) echo "   cargo run" ;;
    esac
}

setup_react_project() {
    validatePkg npx
    npx create-react-app . --template typescript
    
    # Add useful dev dependencies
    npm install -D eslint-config-prettier prettier
    
    # Create prettier config
    cat > .prettierrc << 'EOF'
{
  "semi": true,
  "trailingComma": "es5",
  "singleQuote": true,
  "printWidth": 80,
  "tabWidth": 2
}
EOF
}

setup_node_project() {
    validatePkg npm
    
    npm init -y
    npm install express helmet cors dotenv
    npm install -D nodemon @types/node typescript
    
    # Create basic server
    cat > src/server.ts << 'EOF'
import express from 'express';
import helmet from 'helmet';
import cors from 'cors';

const app = express();
const port = process.env.PORT || 3000;

app.use(helmet());
app.use(cors());
app.use(express.json());

app.get('/', (req, res) => {
  res.json({ message: 'Hello World!' });
});

app.listen(port, () => {
  console.log(`Server running on port ${port}`);
});
EOF
    
    mkdir -p src
}

setup_python_project() {
    validatePkg python3
    
    # Create basic structure
    mkdir -p src tests docs
    touch src/__init__.py tests/__init__.py
    
    # Create requirements.txt
    cat > requirements.txt << 'EOF'
flask>=2.0.0
python-dotenv>=0.19.0
EOF
    
    # Create basic Flask app
    cat > src/app.py << 'EOF'
from flask import Flask, jsonify
import os
from dotenv import load_dotenv

load_dotenv()

app = Flask(__name__)

@app.route('/')
def hello():
    return jsonify({"message": "Hello World!"})

if __name__ == '__main__':
    app.run(debug=True)
EOF
    
    # Create .env file
    echo "FLASK_ENV=development" > .env
}

setup_go_project() {
    validatePkg go
    
    go mod init "$1"
    
    # Create basic main.go
    cat > main.go << 'EOF'
package main

import (
    "fmt"
    "net/http"
    "github.com/gin-gonic/gin"
)

func main() {
    r := gin.Default()
    
    r.GET("/", func(c *gin.Context) {
        c.JSON(http.StatusOK, gin.H{
            "message": "Hello World!",
        })
    })
    
    fmt.Println("Server starting on :8080")
    r.Run(":8080")
}
EOF
    
    go get github.com/gin-gonic/gin
}

setup_rust_project() {
    validatePkg cargo
    
    cargo init . --name "$1"
    
    # Add dependencies to Cargo.toml
    cat >> Cargo.toml << 'EOF'

[dependencies]
actix-web = "4"
tokio = { version = "1", features = ["macros", "rt-multi-thread"] }
serde = { version = "1.0", features = ["derive"] }
EOF
    
    # Create basic actix-web server
    cat > src/main.rs << 'EOF'
use actix_web::{web, App, HttpResponse, HttpServer, Result};
use serde::Serialize;

#[derive(Serialize)]
struct Response {
    message: String,
}

async fn hello() -> Result<HttpResponse> {
    Ok(HttpResponse::Ok().json(Response {
        message: "Hello World!".to_string(),
    }))
}

#[actix_web::main]
async fn main() -> std::io::Result<()> {
    println!("Server starting on http://localhost:8080");
    
    HttpServer::new(|| {
        App::new()
            .route("/", web::get().to(hello))
    })
    .bind("127.0.0.1:8080")?
    .run()
    .await
}
EOF
}

setup_custom_project() {
    # Create basic structure
    mkdir -p src docs tests
    
    # Create README
    cat > README.md << EOF
# $1

## Description

Add your project description here.

## Setup

\`\`\`bash
# Add setup instructions
\`\`\`

## Usage

\`\`\`bash
# Add usage examples
\`\`\`
EOF
    
    # Create basic gitignore
    cat > .gitignore << 'EOF'
# Dependencies
node_modules/
*.log

# Build outputs
dist/
build/

# Environment
.env
.env.local

# IDEs
.vscode/
.idea/

# OS
.DS_Store
Thumbs.db
EOF
}

main "$@"
```

---

## Deployment & DevOps Scripts

### 4. Docker Deployment Helper

**File**: `bin/docker/deploy-stack.sh`

```bash
#!/usr/bin/env bash
### DOC
# Docker stack deployment with health checks and rollback
# Supports multiple environments and configuration validation
### DOC
set -euo pipefail

source "$DRUN_CONFIG/helpers/pkg.sh"

validatePkg docker

main() {
    local environment="${1:-staging}"
    local stack_name="${2:-app}"
    
    echo "🐳 Docker Stack Deployment"
    echo "Environment: $environment"
    echo "Stack: $stack_name"
    echo
    
    # Validate docker-compose file exists
    local compose_file="docker-compose.${environment}.yml"
    if [[ ! -f "$compose_file" ]]; then
        echo "❌ Compose file not found: $compose_file"
        exit 1
    fi
    
    # Validate configuration
    echo "🔍 Validating configuration..."
    if ! docker-compose -f "$compose_file" config > /dev/null; then
        echo "❌ Invalid docker-compose configuration"
        exit 1
    fi
    
    # Show what will be deployed
    echo "📋 Services to deploy:"
    docker-compose -f "$compose_file" config --services | sed 's/^/  - /'
    echo
    
    # Confirm deployment
    read -r -p "Deploy to $environment? [y/N]: " confirm
    if [[ ! "$confirm" =~ ^[Yy]$ ]]; then
        echo "❌ Deployment cancelled"
        exit 0
    fi
    
    # Deploy stack
    echo "🚀 Deploying stack..."
    docker stack deploy -c "$compose_file" "$stack_name"
    
    # Wait for services to be ready
    echo "⏳ Waiting for services to start..."
    wait_for_services "$stack_name"
    
    # Health check
    echo "🔍 Running health checks..."
    if health_check "$stack_name"; then
        echo "✅ Deployment successful!"
        show_service_status "$stack_name"
    else
        echo "❌ Health checks failed"
        echo "🔄 Rolling back..."
        rollback_deployment "$stack_name"
        exit 1
    fi
}

wait_for_services() {
    local stack_name="$1"
    local timeout=300
    local elapsed=0
    
    while [[ $elapsed -lt $timeout ]]; do
        local pending_services
        pending_services=$(docker service ls --filter "label=com.docker.stack.namespace=$stack_name" --format "{{.Replicas}}" | grep -c "0/")
        
        if [[ $pending_services -eq 0 ]]; then
            return 0
        fi
        
        echo "  ⏳ $pending_services services still starting..."
        sleep 10
        ((elapsed += 10))
    done
    
    echo "❌ Timeout waiting for services to start"
    return 1
}

health_check() {
    local stack_name="$1"
    
    # Check if all replicas are running
    local total_replicas running_replicas
    total_replicas=$(docker service ls --filter "label=com.docker.stack.namespace=$stack_name" --format "{{.Replicas}}" | cut -d'/' -f2 | paste -sd+ | bc)
    running_replicas=$(docker service ls --filter "label=com.docker.stack.namespace=$stack_name" --format "{{.Replicas}}" | cut -d'/' -f1 | paste -sd+ | bc)
    
    if [[ $running_replicas -eq $total_replicas ]]; then
        return 0
    else
        return 1
    fi
}

show_service_status() {
    local stack_name="$1"
    
    echo
    echo "📊 Service Status:"
    docker service ls --filter "label=com.docker.stack.namespace=$stack_name"
}

rollback_deployment() {
    local stack_name="$1"
    
    echo "🔄 Rolling back deployment..."
    
    # Get all services in the stack
    local services
    mapfile -t services < <(docker service ls --filter "label=com.docker.stack.namespace=$stack_name" --format "{{.Name}}")
    
    # Rollback each service
    for service in "${services[@]}"; do
        echo "  🔄 Rolling back $service..."
        docker service rollback "$service"
    done
    
    echo "✅ Rollback completed"
}

main "$@"
```

---

## Usage Instructions

To use these examples:

1. **Copy scripts to your DotRun installation:**
   ```bash
   # Copy to appropriate category directory
   cp script.sh ~/.config/dotrun/bin/category/
   chmod +x ~/.config/dotrun/bin/category/script.sh
   ```

2. **Run scripts:**
   ```bash
   drun git/branch-cleanup
   drun project/new-project my-app react
   drun docker/deploy-stack production
   ```

3. **View documentation:**
   ```bash
   drun help git/branch-cleanup
   drun docs project/new-project
   ```

## Next Steps

- Check out [Team Collaboration](Team-Collaboration) to share these scripts with your team
- Visit [Best Practices](Best-Practices) for script development guidelines
- See [Workflow Recipes](Workflow-Recipes) for complete workflow examples
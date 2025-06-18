# Workflow Recipes

This page provides complete, real-world workflow examples using DotRun. Each recipe includes the full setup, scripts, and team collaboration patterns.

## 📖 Table of Contents

- [Full-Stack Development Workflow](#full-stack-development-workflow)
- [DevOps Deployment Pipeline](#devops-deployment-pipeline)
- [Data Science Team Workflow](#data-science-team-workflow)
- [QA Automation Workflow](#qa-automation-workflow)
- [Startup Development Workflow](#startup-development-workflow)
- [Enterprise Multi-Team Setup](#enterprise-multi-team-setup)

---

## Full-Stack Development Workflow

**Scenario**: Web development team with React frontend, Node.js backend, and PostgreSQL database.

### Team Structure
- 3 Frontend developers
- 2 Backend developers  
- 1 Full-stack developer
- 1 DevOps engineer

### Collection Setup

**Repository**: `company/fullstack-tools`

```bash
# Initialize collection
mkdir fullstack-tools && cd fullstack-tools
drun export . fullstack-tools --git

# Create collection structure
mkdir -p bin/{frontend,backend,database,deployment}
mkdir -p docs/{frontend,backend,database,deployment}
mkdir -p helpers
```

**Collection Metadata** (`.drun-collection.yml`):
```yaml
name: "fullstack-tools"
description: "Complete web development workflow tools"
author: "Development Team"
version: "1.0.0"
dependencies:
  - node
  - npm
  - docker
  - git
  - psql
optional_dependencies:
  - yarn
  - docker-compose
  - heroku
categories:
  - frontend
  - backend
  - database
  - deployment
```

### Frontend Scripts

**`bin/frontend/dev-server.sh`**:
```bash
#!/usr/bin/env bash
### DOC
# Start React development server with hot reload
# Includes environment setup and dependency checks
### DOC
set -euo pipefail

source "$DRUN_CONFIG/helpers/pkg.sh"
validatePkg node npm

main() {
    if [[ ! -f "package.json" ]]; then
        echo "❌ No package.json found. Run from React project root."
        exit 1
    fi
    
    echo "🚀 Starting React development server..."
    
    # Install dependencies if node_modules missing
    if [[ ! -d "node_modules" ]]; then
        echo "📦 Installing dependencies..."
        npm install
    fi
    
    # Start development server
    BROWSER=none npm start
    
    echo "✅ Development server started at http://localhost:3000"
}

main "$@"
```

**`bin/frontend/build-production.sh`**:
```bash
#!/usr/bin/env bash
### DOC
# Build optimized production React bundle
# Includes bundle analysis and size warnings
### DOC
set -euo pipefail

source "$DRUN_CONFIG/helpers/pkg.sh"
validatePkg node npm

main() {
    echo "🏗️  Building production React app..."
    
    # Clean previous build
    rm -rf build/
    
    # Build with production optimizations
    NODE_ENV=production npm run build
    
    # Show build info
    echo "📊 Build completed!"
    echo "📁 Build size:"
    du -sh build/
    
    # Check for large files
    echo "🔍 Large files (>500KB):"
    find build/ -size +500k -type f -exec ls -lh {} \; | awk '{ print $5 "\t" $9 }'
    
    echo "✅ Production build ready in build/ directory"
}

main "$@"
```

### Backend Scripts

**`bin/backend/dev-server.sh`**:
```bash
#!/usr/bin/env bash
### DOC
# Start Node.js backend with auto-restart
# Includes database connection check
### DOC
set -euo pipefail

source "$DRUN_CONFIG/helpers/pkg.sh"
validatePkg node npm

main() {
    if [[ ! -f "server.js" && ! -f "app.js" && ! -f "index.js" ]]; then
        echo "❌ No main server file found"
        exit 1
    fi
    
    echo "🚀 Starting Node.js development server..."
    
    # Check database connection
    if ! drun backend/check-db-connection; then
        echo "⚠️  Database connection failed, starting anyway..."
    fi
    
    # Install dependencies
    if [[ ! -d "node_modules" ]]; then
        npm install
    fi
    
    # Start with nodemon for auto-restart
    if command -v nodemon >/dev/null; then
        nodemon server.js
    else
        echo "💡 Tip: Install nodemon for auto-restart: npm install -g nodemon"
        node server.js
    fi
}

main "$@"
```

**`bin/backend/check-db-connection.sh`**:
```bash
#!/usr/bin/env bash
### DOC
# Verify database connection and schema
### DOC
set -euo pipefail

source "$DRUN_CONFIG/helpers/pkg.sh"
validatePkg psql

main() {
    local db_url="${DATABASE_URL:-postgresql://localhost:5432/myapp}"
    
    echo "🔍 Checking database connection..."
    
    if psql "$db_url" -c "SELECT 1;" >/dev/null 2>&1; then
        echo "✅ Database connection successful"
        
        # Check if tables exist
        local table_count
        table_count=$(psql "$db_url" -t -c "SELECT count(*) FROM information_schema.tables WHERE table_schema = 'public';" | xargs)
        
        echo "📊 Found $table_count tables in database"
        return 0
    else
        echo "❌ Database connection failed"
        echo "💡 Check DATABASE_URL: $db_url"
        return 1
    fi
}

main "$@"
```

### Database Scripts

**`bin/database/setup-dev.sh`**:
```bash
#!/usr/bin/env bash
### DOC
# Set up development database with sample data
### DOC
set -euo pipefail

source "$DRUN_CONFIG/helpers/pkg.sh"
validatePkg psql docker

main() {
    local db_name="${1:-myapp_dev}"
    
    echo "🗄️  Setting up development database: $db_name"
    
    # Start PostgreSQL with Docker if not running
    if ! pgrep -x "postgres" > /dev/null; then
        echo "🐳 Starting PostgreSQL with Docker..."
        docker run -d \
            --name postgres-dev \
            -e POSTGRES_DB="$db_name" \
            -e POSTGRES_USER=dev \
            -e POSTGRES_PASSWORD=password \
            -p 5432:5432 \
            postgres:13
        
        echo "⏳ Waiting for PostgreSQL to start..."
        sleep 5
    fi
    
    # Run migrations
    if [[ -f "migrations/init.sql" ]]; then
        echo "🔄 Running migrations..."
        psql "postgresql://dev:password@localhost:5432/$db_name" < migrations/init.sql
    fi
    
    # Load sample data
    if [[ -f "seeds/sample_data.sql" ]]; then
        echo "🌱 Loading sample data..."
        psql "postgresql://dev:password@localhost:5432/$db_name" < seeds/sample_data.sql
    fi
    
    echo "✅ Development database ready!"
    echo "🔗 Connection string: postgresql://dev:password@localhost:5432/$db_name"
}

main "$@"
```

### Deployment Scripts

**`bin/deployment/deploy-staging.sh`**:
```bash
#!/usr/bin/env bash
### DOC
# Deploy full-stack application to staging environment
### DOC
set -euo pipefail

source "$DRUN_CONFIG/helpers/git.sh"
source "$DRUN_CONFIG/helpers/pkg.sh"
validatePkg git docker

main() {
    echo "🚀 Deploying to staging environment..."
    
    # Ensure we're on main branch
    local current_branch
    current_branch=$(git_current_branch)
    if [[ "$current_branch" != "main" ]]; then
        echo "❌ Must deploy from main branch (currently on $current_branch)"
        exit 1
    fi
    
    # Build frontend
    echo "🏗️  Building frontend..."
    cd frontend/
    drun fullstack/build-production
    cd ..
    
    # Build backend Docker image
    echo "🐳 Building backend Docker image..."
    docker build -t myapp-backend:staging backend/
    
    # Deploy with docker-compose
    echo "📦 Deploying with docker-compose..."
    docker-compose -f docker-compose.staging.yml up -d
    
    # Wait for services
    echo "⏳ Waiting for services to start..."
    sleep 30
    
    # Health check
    if drun deployment/health-check staging; then
        echo "✅ Staging deployment successful!"
        echo "🌐 Frontend: https://staging.myapp.com"
        echo "🔗 API: https://api-staging.myapp.com"
    else
        echo "❌ Health check failed"
        drun deployment/rollback staging
        exit 1
    fi
}

main "$@"
```

### Team Usage

**Daily Developer Workflow**:
```bash
# Team member imports collection
drun import git@github.com:company/fullstack-tools.git fs

# Start development environment
drun fs/database/setup-dev
drun fs/backend/dev-server &
drun fs/frontend/dev-server

# Build and test
drun fs/frontend/build-production
drun fs/backend/run-tests

# Deploy to staging
drun fs/deployment/deploy-staging
```

---

## DevOps Deployment Pipeline

**Scenario**: DevOps team managing microservices on Kubernetes with CI/CD pipeline.

### Collection Setup

**Repository**: `company/devops-pipeline`

### Infrastructure Scripts

**`bin/infrastructure/setup-cluster.sh`**:
```bash
#!/usr/bin/env bash
### DOC
# Set up Kubernetes cluster with monitoring and ingress
### DOC
set -euo pipefail

source "$DRUN_CONFIG/helpers/pkg.sh"
validatePkg kubectl helm

main() {
    local cluster_name="${1:-dev-cluster}"
    local environment="${2:-development}"
    
    echo "🏗️  Setting up Kubernetes cluster: $cluster_name"
    
    # Install ingress controller
    echo "🌐 Installing NGINX Ingress Controller..."
    helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
    helm repo update
    helm install ingress-nginx ingress-nginx/ingress-nginx \
        --create-namespace \
        --namespace ingress-nginx
    
    # Install monitoring stack
    echo "📊 Installing monitoring stack..."
    helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
    helm install monitoring prometheus-community/kube-prometheus-stack \
        --create-namespace \
        --namespace monitoring
    
    # Install cert-manager for TLS
    echo "🔒 Installing cert-manager..."
    helm repo add jetstack https://charts.jetstack.io
    helm install cert-manager jetstack/cert-manager \
        --namespace cert-manager \
        --create-namespace \
        --set installCRDs=true
    
    echo "✅ Cluster setup complete!"
    echo "🔍 Checking cluster status..."
    kubectl get nodes
    kubectl get pods -A
}

main "$@"
```

**`bin/deployment/deploy-microservice.sh`**:
```bash
#!/usr/bin/env bash
### DOC
# Deploy microservice to Kubernetes with zero-downtime
### DOC
set -euo pipefail

source "$DRUN_CONFIG/helpers/pkg.sh"
validatePkg kubectl docker

main() {
    local service_name="$1"
    local environment="${2:-staging}"
    local image_tag="${3:-latest}"
    
    if [[ -z "$service_name" ]]; then
        echo "Usage: drun deploy-microservice <service-name> [environment] [tag]"
        exit 1
    fi
    
    echo "🚀 Deploying $service_name to $environment"
    
    # Validate deployment files exist
    local k8s_dir="k8s/$environment"
    if [[ ! -d "$k8s_dir" ]]; then
        echo "❌ Kubernetes manifests not found: $k8s_dir"
        exit 1
    fi
    
    # Build and push Docker image
    echo "🐳 Building Docker image..."
    docker build -t "myregistry.com/$service_name:$image_tag" .
    docker push "myregistry.com/$service_name:$image_tag"
    
    # Update image tag in manifests
    echo "📝 Updating deployment manifests..."
    sed -i "s|image: myregistry.com/$service_name:.*|image: myregistry.com/$service_name:$image_tag|g" \
        "$k8s_dir/deployment.yaml"
    
    # Apply Kubernetes manifests
    echo "☸️  Applying Kubernetes manifests..."
    kubectl apply -f "$k8s_dir/" -n "$environment"
    
    # Wait for rollout
    echo "⏳ Waiting for deployment to complete..."
    kubectl rollout status deployment/"$service_name" -n "$environment" --timeout=300s
    
    # Verify deployment
    echo "🔍 Verifying deployment..."
    if kubectl get pods -n "$environment" -l "app=$service_name" | grep -q Running; then
        echo "✅ Deployment successful!"
        
        # Show service status
        kubectl get pods,svc -n "$environment" -l "app=$service_name"
        
        # Run health check
        drun deployment/health-check "$service_name" "$environment"
    else
        echo "❌ Deployment failed!"
        kubectl describe deployment/"$service_name" -n "$environment"
        exit 1
    fi
}

main "$@"
```

### Monitoring Scripts

**`bin/monitoring/check-cluster-health.sh`**:
```bash
#!/usr/bin/env bash
### DOC
# Comprehensive cluster health check with alerting
### DOC
set -euo pipefail

source "$DRUN_CONFIG/helpers/pkg.sh"
validatePkg kubectl

main() {
    echo "🏥 Checking cluster health..."
    
    local issues=0
    
    # Check node status
    echo "🖥️  Checking node status..."
    local not_ready_nodes
    not_ready_nodes=$(kubectl get nodes --no-headers | grep -v " Ready " | wc -l)
    if [[ $not_ready_nodes -gt 0 ]]; then
        echo "❌ $not_ready_nodes nodes not ready!"
        kubectl get nodes | grep -v " Ready "
        ((issues++))
    else
        echo "✅ All nodes ready"
    fi
    
    # Check pod status
    echo "🐳 Checking pod status..."
    local failed_pods
    failed_pods=$(kubectl get pods -A --no-headers | grep -E "(Error|CrashLoopBackOff|Failed)" | wc -l)
    if [[ $failed_pods -gt 0 ]]; then
        echo "❌ $failed_pods pods in failed state!"
        kubectl get pods -A | grep -E "(Error|CrashLoopBackOff|Failed)"
        ((issues++))
    else
        echo "✅ All pods healthy"
    fi
    
    # Check resource usage
    echo "📊 Checking resource usage..."
    kubectl top nodes 2>/dev/null || echo "⚠️  Metrics server not available"
    
    # Check persistent volumes
    echo "💾 Checking persistent volumes..."
    local pv_issues
    pv_issues=$(kubectl get pv --no-headers | grep -v "Bound" | wc -l)
    if [[ $pv_issues -gt 0 ]]; then
        echo "❌ $pv_issues persistent volumes not bound!"
        kubectl get pv | grep -v "Bound"
        ((issues++))
    else
        echo "✅ All persistent volumes bound"
    fi
    
    # Summary
    if [[ $issues -eq 0 ]]; then
        echo "🎉 Cluster is healthy!"
        return 0
    else
        echo "⚠️  Found $issues issues in cluster"
        return 1
    fi
}

main "$@"
```

### Team Workflow

```bash
# DevOps team setup
drun import git@github.com:company/devops-pipeline.git ops

# Daily operations
drun ops/monitoring/check-cluster-health
drun ops/infrastructure/backup-etcd
drun ops/deployment/deploy-microservice auth-service production v1.2.3

# Incident response
drun ops/monitoring/get-cluster-events
drun ops/troubleshooting/debug-pod auth-service-pod
drun ops/deployment/rollback-service auth-service
```

---

## Data Science Team Workflow

**Scenario**: Data science team with Python notebooks, model training, and deployment.

### Collection Setup

**Repository**: `company/datascience-tools`

### Environment Scripts

**`bin/environment/setup-ml-env.sh`**:
```bash
#!/usr/bin/env bash
### DOC
# Set up complete ML development environment
### DOC
set -euo pipefail

main() {
    echo "🧪 Setting up ML development environment..."
    
    # Create conda environment
    if command -v conda >/dev/null; then
        echo "🐍 Creating conda environment..."
        conda create -n mlenv python=3.9 -y
        conda activate mlenv
        
        # Install ML packages
        conda install -c conda-forge \
            jupyter \
            pandas \
            numpy \
            scikit-learn \
            matplotlib \
            seaborn \
            tensorflow \
            pytorch \
            -y
    else
        echo "🐍 Using pip with virtual environment..."
        python -m venv mlenv
        source mlenv/bin/activate
        
        pip install -r requirements-ml.txt
    fi
    
    # Set up Jupyter extensions
    echo "📓 Installing Jupyter extensions..."
    jupyter labextension install @jupyter-widgets/jupyterlab-manager
    
    # Download sample datasets
    echo "📊 Downloading sample datasets..."
    mkdir -p data/samples/
    # Download common datasets for quick experimentation
    
    echo "✅ ML environment ready!"
    echo "🚀 Start with: conda activate mlenv && jupyter lab"
}

main "$@"
```

### Model Training Scripts

**`bin/training/train-model.sh`**:
```bash
#!/usr/bin/env bash
### DOC
# Train ML model with experiment tracking
### DOC
set -euo pipefail

source "$DRUN_CONFIG/helpers/pkg.sh"
validatePkg python

main() {
    local model_type="${1:-regression}"
    local dataset="${2:-default}"
    
    echo "🤖 Training $model_type model on $dataset dataset..."
    
    # Create experiment directory
    local experiment_id="exp_$(date +%Y%m%d_%H%M%S)"
    local exp_dir="experiments/$experiment_id"
    mkdir -p "$exp_dir"
    
    echo "📁 Experiment directory: $exp_dir"
    
    # Run training script with MLflow tracking
    python scripts/train.py \
        --model-type "$model_type" \
        --dataset "$dataset" \
        --experiment-dir "$exp_dir" \
        --track-metrics
    
    # Save model artifacts
    echo "💾 Saving model artifacts..."
    cp models/latest_model.pkl "$exp_dir/"
    cp logs/training.log "$exp_dir/"
    
    # Generate model report
    echo "📊 Generating model report..."
    python scripts/generate_report.py --experiment-dir "$exp_dir"
    
    echo "✅ Training complete!"
    echo "📂 Results in: $exp_dir"
    echo "🔍 View with: drun ds/analysis/view-experiment $experiment_id"
}

main "$@"
```

### Team Usage

```bash
# Data scientist workflow
drun import git@github.com:company/datascience-tools.git ds

# Set up environment
drun ds/environment/setup-ml-env

# Daily workflow
drun ds/data/fetch-latest-data
drun ds/training/train-model classification customer-data
drun ds/analysis/compare-models
drun ds/deployment/deploy-model production model-v2.1
```

---

## QA Automation Workflow

**Scenario**: QA team with automated testing across web and mobile applications.

### Collection Structure

**Repository**: `company/qa-automation`

### Testing Scripts

**`bin/web/run-full-suite.sh`**:
```bash
#!/usr/bin/env bash
### DOC
# Run complete web application test suite
### DOC
set -euo pipefail

source "$DRUN_CONFIG/helpers/pkg.sh"
validatePkg node npm docker

main() {
    local environment="${1:-staging}"
    local browser="${2:-chrome}"
    
    echo "🧪 Running full test suite on $environment ($browser)"
    
    # Start test infrastructure
    echo "🚀 Starting test infrastructure..."
    docker-compose -f docker-compose.test.yml up -d
    
    # Wait for services
    sleep 10
    
    # Run unit tests
    echo "🔬 Running unit tests..."
    npm run test:unit -- --reporter=json > reports/unit-tests.json
    
    # Run integration tests
    echo "🔗 Running integration tests..."
    npm run test:integration -- --env="$environment" > reports/integration-tests.json
    
    # Run E2E tests
    echo "🌐 Running E2E tests..."
    npm run test:e2e -- --browser="$browser" --env="$environment" > reports/e2e-tests.json
    
    # Run accessibility tests
    echo "♿ Running accessibility tests..."
    npm run test:accessibility -- --env="$environment" > reports/accessibility-tests.json
    
    # Generate combined report
    echo "📊 Generating test report..."
    node scripts/generate-report.js
    
    # Cleanup
    docker-compose -f docker-compose.test.yml down
    
    echo "✅ Test suite complete!"
    echo "📊 Report available at: reports/index.html"
}

main "$@"
```

### Performance Testing

**`bin/performance/load-test.sh`**:
```bash
#!/usr/bin/env bash
### DOC
# Run load testing with multiple scenarios
### DOC
set -euo pipefail

source "$DRUN_CONFIG/helpers/pkg.sh"
validatePkg k6

main() {
    local target_url="$1"
    local test_type="${2:-standard}"
    
    if [[ -z "$target_url" ]]; then
        echo "Usage: drun load-test <target-url> [test-type]"
        echo "Test types: standard, spike, soak, stress"
        exit 1
    fi
    
    echo "⚡ Running $test_type load test on $target_url"
    
    # Create test results directory
    local test_dir="performance-results/$(date +%Y%m%d_%H%M%S)"
    mkdir -p "$test_dir"
    
    case "$test_type" in
        standard)
            k6 run --out json="$test_dir/results.json" \
                   --vus 10 --duration 5m \
                   --env TARGET_URL="$target_url" \
                   scripts/standard-load.js
            ;;
        spike)
            k6 run --out json="$test_dir/results.json" \
                   --stage 2m:10 --stage 1m:50 --stage 2m:10 \
                   --env TARGET_URL="$target_url" \
                   scripts/spike-test.js
            ;;
        soak)
            k6 run --out json="$test_dir/results.json" \
                   --vus 20 --duration 30m \
                   --env TARGET_URL="$target_url" \
                   scripts/soak-test.js
            ;;
        stress)
            k6 run --out json="$test_dir/results.json" \
                   --stage 5m:100 --stage 10m:100 --stage 5m:0 \
                   --env TARGET_URL="$target_url" \
                   scripts/stress-test.js
            ;;
    esac
    
    # Generate HTML report
    echo "📊 Generating performance report..."
    node scripts/k6-to-html.js "$test_dir/results.json" "$test_dir/report.html"
    
    echo "✅ Load test complete!"
    echo "📂 Results in: $test_dir"
}

main "$@"
```

### Team Usage

```bash
# QA team setup
drun import git@github.com:company/qa-automation.git qa

# Daily testing
drun qa/web/run-smoke-tests staging
drun qa/api/test-endpoints production
drun qa/mobile/run-device-tests

# Performance testing
drun qa/performance/load-test https://staging.app.com standard
drun qa/performance/monitor-metrics 30

# Test reporting
drun qa/reporting/generate-dashboard
drun qa/reporting/send-results team-slack
```

---

## Startup Development Workflow

**Scenario**: Small startup with rapid development and deployment needs.

### All-in-One Collection

**Repository**: `startup/dev-tools`

### Quick Development Scripts

**`bin/full-stack/quick-deploy.sh`**:
```bash
#!/usr/bin/env bash
### DOC
# Deploy entire application stack in under 5 minutes
### DOC
set -euo pipefail

main() {
    local environment="${1:-staging}"
    
    echo "🚀 Quick deployment to $environment..."
    
    # Build frontend
    echo "⚛️  Building React app..."
    cd frontend && npm run build && cd ..
    
    # Build backend
    echo "🟢 Building Node.js app..."
    cd backend && npm run build && cd ..
    
    # Deploy to cloud
    case "$environment" in
        staging)
            echo "☁️  Deploying to Heroku staging..."
            git push heroku-staging main
            ;;
        production)
            echo "☁️  Deploying to Heroku production..."
            git push heroku-production main
            ;;
    esac
    
    # Update database
    echo "🗄️  Running migrations..."
    heroku run npm run migrate --app myapp-$environment
    
    echo "✅ Deployment complete!"
    echo "🌐 URL: https://myapp-$environment.herokuapp.com"
}

main "$@"
```

**`bin/development/setup-everything.sh`**:
```bash
#!/usr/bin/env bash
### DOC
# Set up complete development environment for new team members
### DOC
set -euo pipefail

main() {
    echo "🏗️  Setting up complete development environment..."
    
    # Install system dependencies
    if [[ "$OSTYPE" == "darwin"* ]]; then
        # macOS
        if ! command -v brew >/dev/null; then
            echo "🍺 Installing Homebrew..."
            /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
        fi
        
        brew install node postgresql redis
    else
        # Linux
        sudo apt update
        sudo apt install -y nodejs npm postgresql redis-server
    fi
    
    # Set up databases
    echo "🗄️  Setting up databases..."
    createdb myapp_development
    createdb myapp_test
    
    # Install project dependencies
    echo "📦 Installing frontend dependencies..."
    cd frontend && npm install && cd ..
    
    echo "📦 Installing backend dependencies..."
    cd backend && npm install && cd ..
    
    # Set up environment files
    echo "⚙️  Creating environment files..."
    cp frontend/.env.example frontend/.env
    cp backend/.env.example backend/.env
    
    # Run initial setup
    echo "🚀 Running initial setup..."
    cd backend && npm run setup && cd ..
    
    echo "✅ Development environment ready!"
    echo "🚀 Start development with: drun startup/development/start-all"
}

main "$@"
```

### Team Usage

```bash
# New developer onboarding
drun import git@github.com:startup/dev-tools.git startup
drun startup/development/setup-everything

# Daily development
drun startup/development/start-all
drun startup/testing/run-quick-tests
drun startup/full-stack/quick-deploy staging

# Production deployment
drun startup/full-stack/quick-deploy production
drun startup/monitoring/check-all-systems
```

---

## Enterprise Multi-Team Setup

**Scenario**: Large enterprise with multiple teams and complex infrastructure.

### Shared Infrastructure Collection

**Repository**: `enterprise/infrastructure`

### Team-Specific Collections

- **Frontend Teams**: `enterprise/frontend-tools`
- **Backend Teams**: `enterprise/backend-tools`  
- **Data Teams**: `enterprise/data-tools`
- **Security Teams**: `enterprise/security-tools`
- **Platform Teams**: `enterprise/platform-tools`

### Enterprise Workflow

```bash
# Each team imports shared infrastructure
drun import git@enterprise.com/infrastructure.git infra

# Teams import their specific collections
drun import git@enterprise.com/frontend-tools.git frontend
drun import git@enterprise.com/backend-tools.git backend
drun import git@enterprise.com/security-tools.git security

# Cross-team collaboration
drun infra/kubernetes/create-namespace my-team
drun security/scan/vulnerability-check my-application
drun frontend/build/optimize-bundle
drun backend/deploy/blue-green production

# Monitoring and compliance
drun infra/monitoring/enterprise-dashboard
drun security/compliance/audit-all-systems
drun infra/backup/disaster-recovery-test
```

---

Each workflow recipe demonstrates how DotRun scales from individual developers to enterprise teams while maintaining simplicity and separation of concerns. The key is organizing scripts by function and team boundaries while enabling cross-team collaboration through shared collections.
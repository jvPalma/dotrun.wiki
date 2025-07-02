# Full-Stack Development Workflow

Complete workflow guide for web development teams using React frontend, Node.js backend, and PostgreSQL database.

## Team Structure

- 3 Frontend developers
- 2 Backend developers  
- 1 Full-stack developer
- 1 DevOps engineer

## Collection Setup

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

## Frontend Scripts

### Development Server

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

### Production Build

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

### Testing Scripts

**`bin/frontend/run-tests.sh`**:
```bash
#!/usr/bin/env bash
### DOC
# Run comprehensive frontend test suite
# Includes unit tests, integration tests, and coverage
### DOC
set -euo pipefail

source "$DRUN_CONFIG/helpers/pkg.sh"
validatePkg node npm

main() {
    local test_type="${1:-all}"
    
    echo "🧪 Running frontend tests: $test_type"
    
    case "$test_type" in
        unit)
            npm run test:unit -- --coverage
            ;;
        integration)
            npm run test:integration
            ;;
        e2e)
            npm run test:e2e
            ;;
        all|*)
            echo "🔬 Running unit tests..."
            npm run test:unit -- --coverage
            
            echo "🔗 Running integration tests..."
            npm run test:integration
            
            echo "🌐 Running E2E tests..."
            npm run test:e2e
            ;;
    esac
    
    echo "✅ Frontend tests completed!"
}

main "$@"
```

## Backend Scripts

### Development Server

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

### Database Connection Check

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

### API Testing

**`bin/backend/test-api.sh`**:
```bash
#!/usr/bin/env bash
### DOC
# Test API endpoints with comprehensive checks
### DOC
set -euo pipefail

source "$DRUN_CONFIG/helpers/pkg.sh"
validatePkg curl jq

main() {
    local base_url="${1:-http://localhost:3001}"
    
    echo "🔍 Testing API endpoints at $base_url"
    
    # Health check
    echo "🏥 Checking health endpoint..."
    if curl -s "$base_url/health" | jq -e '.status == "ok"' >/dev/null; then
        echo "✅ Health check passed"
    else
        echo "❌ Health check failed"
        return 1
    fi
    
    # Test authentication
    echo "🔐 Testing authentication..."
    local token
    token=$(curl -s -X POST "$base_url/auth/login" \
        -H "Content-Type: application/json" \
        -d '{"username":"test","password":"test"}' | jq -r '.token')
    
    if [[ "$token" != "null" && -n "$token" ]]; then
        echo "✅ Authentication successful"
    else
        echo "❌ Authentication failed"
        return 1
    fi
    
    # Test protected endpoint
    echo "🛡️  Testing protected endpoint..."
    if curl -s "$base_url/api/user" \
        -H "Authorization: Bearer $token" | jq -e '.id' >/dev/null; then
        echo "✅ Protected endpoint accessible"
    else
        echo "❌ Protected endpoint failed"
        return 1
    fi
    
    echo "✅ All API tests passed!"
}

main "$@"
```

## Database Scripts

### Development Setup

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

### Migration Runner

**`bin/database/migrate.sh`**:
```bash
#!/usr/bin/env bash
### DOC
# Run database migrations with rollback support
### DOC
set -euo pipefail

source "$DRUN_CONFIG/helpers/pkg.sh"
validatePkg psql

main() {
    local action="${1:-up}"
    local db_url="${DATABASE_URL:-postgresql://dev:password@localhost:5432/myapp_dev}"
    
    echo "🔄 Running database migrations: $action"
    
    case "$action" in
        up)
            echo "⬆️  Applying migrations..."
            for migration in migrations/*.up.sql; do
                if [[ -f "$migration" ]]; then
                    echo "📝 Applying $(basename "$migration")"
                    psql "$db_url" < "$migration"
                fi
            done
            ;;
        down)
            echo "⬇️  Rolling back migrations..."
            for migration in migrations/*.down.sql; do
                if [[ -f "$migration" ]]; then
                    echo "↩️  Rolling back $(basename "$migration")"
                    psql "$db_url" < "$migration"
                fi
            done
            ;;
        status)
            echo "📊 Migration status..."
            psql "$db_url" -c "SELECT * FROM schema_migrations ORDER BY version DESC LIMIT 10;"
            ;;
        *)
            echo "Usage: drun database/migrate [up|down|status]"
            exit 1
            ;;
    esac
    
    echo "✅ Migration $action completed!"
}

main "$@"
```

## Deployment Scripts

### Staging Deployment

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

### Health Check

**`bin/deployment/health-check.sh`**:
```bash
#!/usr/bin/env bash
### DOC
# Comprehensive health check for deployed application
### DOC
set -euo pipefail

source "$DRUN_CONFIG/helpers/pkg.sh"
validatePkg curl

main() {
    local environment="${1:-staging}"
    
    case "$environment" in
        staging)
            local frontend_url="https://staging.myapp.com"
            local api_url="https://api-staging.myapp.com"
            ;;
        production)
            local frontend_url="https://myapp.com"
            local api_url="https://api.myapp.com"
            ;;
        *)
            echo "❌ Unknown environment: $environment"
            exit 1
            ;;
    esac
    
    echo "🏥 Running health checks for $environment..."
    
    # Check frontend
    echo "🌐 Checking frontend at $frontend_url..."
    if curl -s -f "$frontend_url" >/dev/null; then
        echo "✅ Frontend is accessible"
    else
        echo "❌ Frontend health check failed"
        return 1
    fi
    
    # Check API health endpoint
    echo "🔗 Checking API at $api_url..."
    if curl -s "$api_url/health" | grep -q "ok"; then
        echo "✅ API is healthy"
    else
        echo "❌ API health check failed"
        return 1
    fi
    
    # Check database connectivity
    echo "🗄️  Checking database connectivity..."
    if curl -s "$api_url/health/db" | grep -q "connected"; then
        echo "✅ Database is connected"
    else
        echo "❌ Database connectivity check failed"
        return 1
    fi
    
    echo "✅ All health checks passed for $environment!"
}

main "$@"
```

## Team Usage

### Daily Developer Workflow

```bash
# Team member imports collection
drun import git@github.com:company/fullstack-tools.git fs

# Start development environment
drun fs/database/setup-dev
drun fs/backend/dev-server &
drun fs/frontend/dev-server

# Run tests before committing
drun fs/frontend/run-tests
drun fs/backend/test-api

# Build and test
drun fs/frontend/build-production
drun fs/backend/run-tests

# Deploy to staging
drun fs/deployment/deploy-staging
```

### Code Review Workflow

```bash
# Reviewer runs automated checks
drun fs/frontend/run-tests unit
drun fs/backend/test-api http://localhost:3001
drun fs/deployment/health-check staging

# Performance testing
drun fs/frontend/build-production
ls -la frontend/build/  # Check bundle sizes
```

### Release Workflow

```bash
# Final testing
drun fs/frontend/run-tests all
drun fs/backend/test-api

# Deploy to staging for final QA
drun fs/deployment/deploy-staging
drun fs/deployment/health-check staging

# Production deployment (after approval)
drun fs/deployment/deploy-production
drun fs/deployment/health-check production
```

## Integration with CI/CD

### GitHub Actions Integration

```yaml
name: Full-Stack CI/CD
on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Install DotRun
        run: curl -fsSL https://raw.githubusercontent.com/jvPalma/dotrun/master/install.sh | sh
      - name: Import team tools
        run: drun import . fs
      - name: Run frontend tests
        run: drun fs/frontend/run-tests
      - name: Run backend tests
        run: drun fs/backend/test-api
      
  deploy:
    needs: test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to staging
        run: drun fs/deployment/deploy-staging
```

## Best Practices

### Script Organization
- Keep scripts focused on single responsibilities
- Use consistent naming conventions
- Document all environment dependencies
- Include comprehensive error handling

### Team Collaboration
- Regular collection updates with team sync
- Code review for shared scripts
- Consistent environment setup across team
- Documentation maintenance

### Environment Management
- Separate configurations for dev/staging/production
- Environment-specific scripts and settings
- Secure credential management
- Automated environment setup

---

This full-stack workflow provides a complete development pipeline that scales from individual developers to large teams while maintaining consistency and reliability across all environments.
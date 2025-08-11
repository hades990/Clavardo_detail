# Local Development Guide

## Makefile Commands

### Development Commands
```bash
# Start all development servers
make dev-all

# Start individual servers
make dev-backend      # FastAPI backend on port 8000
make dev-frontend     # Next.js dashboard on port 3000
make dev-widget       # Widget demo on port 3001

# Setup and installation
make setup           # Complete development environment setup
make install         # Install all dependencies
```

### Database Commands
```bash
make db-reset        # Reset database and run migrations
make db-migrate      # Run database migrations
make db-seed         # Seed database with test data
```

### Testing Commands
```bash
make test            # Run all tests
make test-unit       # Run unit tests only
make test-integration # Run integration tests
make test-e2e        # Run end-to-end tests
make test-ai         # Run AI-specific tests
make test-watch      # Run tests in watch mode
```

### Code Quality Commands
```bash
make lint            # Run linting
make format          # Format code
make type-check      # Run type checking
```

### Cleanup Commands
```bash
make clean           # Clean build artifacts
```

## Complete Makefile
```makefile
.PHONY: help setup install dev-backend dev-frontend dev-widget dev-all test clean

help:
	@echo "Clavardo Development Commands"
	@echo ""
	@echo "Setup:"
	@echo "  setup           Setup development environment"
	@echo "  install         Install all dependencies"
	@echo ""
	@echo "Development:"
	@echo "  dev-backend     Start FastAPI backend server"
	@echo "  dev-frontend    Start Next.js admin dashboard"
	@echo "  dev-widget      Start widget development server"
	@echo "  dev-all         Start all development servers"
	@echo ""
	@echo "Database:"
	@echo "  db-reset        Reset database and run migrations"
	@echo "  db-migrate      Run database migrations"
	@echo "  db-seed         Seed database with test data"
	@echo ""
	@echo "Testing:"
	@echo "  test            Run all tests"
	@echo "  test-unit       Run unit tests only"
	@echo "  test-integration Run integration tests"
	@echo "  test-e2e        Run end-to-end tests"
	@echo "  test-ai         Run AI-specific tests"
	@echo ""
	@echo "Code Quality:"
	@echo "  lint            Run linting"
	@echo "  format          Format code"
	@echo "  type-check      Run type checking"
	@echo ""
	@echo "Deployment:"
	@echo "  build           Build all components"
	@echo "  deploy-staging  Deploy to staging"
	@echo "  deploy-prod     Deploy to production"

# Setup commands
setup:
	@chmod +x scripts/setup-dev-environment.sh
	@./scripts/setup-dev-environment.sh

install:
	@echo "Installing Python dependencies..."
	@cd backend && source .venv/bin/activate && pip install -r requirements.txt
	@echo "Installing Node.js dependencies..."
	@cd admin-dashboard && npm install
	@cd widget && npm install

# Development servers
dev-backend:
	@echo "Starting FastAPI backend server..."
	@cd backend && source .venv/bin/activate && uvicorn app.main:app --reload --port 8000

dev-frontend:
	@echo "Starting Next.js admin dashboard..."
	@cd admin-dashboard && npm run dev

dev-widget:
	@echo "Starting widget development server..."
	@cd widget && npm run dev

dev-all:
	@echo "Starting all development servers..."
	@echo "Backend will be available at: http://localhost:8000"
	@echo "Admin dashboard will be available at: http://localhost:3000"
	@echo "Widget demo will be available at: http://localhost:3001"
	@echo ""
	@make -j3 dev-backend dev-frontend dev-widget

# Database commands
db-reset:
	@echo "Resetting database..."
	@docker-compose down postgres
	@docker-compose up -d postgres
	@sleep 5
	@cd backend && source .venv/bin/activate && alembic upgrade head
	@make db-seed

db-migrate:
	@echo "Running database migrations..."
	@cd backend && source .venv/bin/activate && alembic upgrade head

db-seed:
	@echo "Seeding database with test data..."
	@cd backend && source .venv/bin/activate && python scripts/seed_test_data.py

# Testing commands
test:
	@echo "Running all tests..."
	@cd backend && source .venv/bin/activate && pytest

test-unit:
	@echo "Running unit tests..."
	@cd backend && source .venv/bin/activate && pytest tests/unit/

test-integration:
	@echo "Running integration tests..."
	@cd backend && source .venv/bin/activate && pytest tests/integration/

test-e2e:
	@echo "Running end-to-end tests..."
	@cd backend && source .venv/bin/activate && pytest tests/e2e/ --slow

test-ai:
	@echo "Running AI-specific tests..."
	@cd backend && source .venv/bin/activate && pytest tests/ai/ -v

test-watch:
	@echo "Running tests in watch mode..."
	@cd backend && source .venv/bin/activate && pytest-watch

# Code quality commands
lint:
	@echo "Running linting..."
	@cd backend && source .venv/bin/activate && flake8 app/
	@cd backend && source .venv/bin/activate && pylint app/
	@cd admin-dashboard && npm run lint
	@cd widget && npm run lint

format:
	@echo "Formatting code..."
	@cd backend && source .venv/bin/activate && black app/
	@cd backend && source .venv/bin/activate && isort app/
	@cd admin-dashboard && npm run format
	@cd widget && npx prettier --write src/

type-check:
	@echo "Running type checking..."
	@cd backend && source .venv/bin/activate && mypy app/
	@cd admin-dashboard && npm run type-check

# Build commands
build:
	@echo "Building all components..."
	@cd backend && source .venv/bin/activate && python -m build
	@cd admin-dashboard && npm run build
	@cd widget && npm run build

# Deployment commands
deploy-staging:
	@echo "Deploying to staging..."
	@vercel --env staging

deploy-prod:
	@echo "Deploying to production..."
	@vercel --env production

# Cleanup
clean:
	@echo "Cleaning up..."
	@rm -rf .pytest_cache
	@rm -rf backend/__pycache__
	@rm -rf backend/**/__pycache__
	@cd admin-dashboard && npm run clean || true
	@cd widget && npm run clean || true
```

## IDE Configuration

### VS Code/Cursor Settings
```json
// .vscode/settings.json
{
    "python.defaultInterpreterPath": ".venv/bin/python",
    "python.linting.enabled": true,
    "python.linting.flake8Enabled": true,
    "python.linting.pylintEnabled": true,
    "python.formatting.provider": "black",
    "python.sortImports.path": "isort",
    "python.testing.pytestEnabled": true,
    "python.testing.pytestArgs": [
        "backend/tests"
    ],
    "editor.formatOnSave": true,
    "editor.codeActionsOnSave": {
        "source.organizeImports": true
    },
    "files.exclude": {
        "**/__pycache__": true,
        "**/.pytest_cache": true,
        "**/node_modules": true,
        "**/.next": true
    },
    "typescript.preferences.importModuleSpecifier": "relative",
    "eslint.workingDirectories": [
        "admin-dashboard",
        "widget"
    ]
}
```

### Debug Configuration
```json
// .vscode/launch.json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "FastAPI Backend",
            "type": "python",
            "request": "launch",
            "program": "-m",
            "args": [
                "uvicorn",
                "app.main:app",
                "--reload",
                "--port",
                "8000"
            ],
            "envFile": "${workspaceFolder}/backend/.env",
            "console": "integratedTerminal",
            "cwd": "${workspaceFolder}/backend"
        },
        {
            "name": "Debug AI Tests",
            "type": "python",
            "request": "launch",
            "program": "-m",
            "args": [
                "pytest",
                "tests/ai/",
                "-v",
                "--tb=short"
            ],
            "envFile": "${workspaceFolder}/backend/.env.test",
            "console": "integratedTerminal",
            "cwd": "${workspaceFolder}/backend"
        }
    ]
}
```

## Docker Development Environment

### Docker Compose Configuration
```yaml
# docker-compose.yml
version: '3.8'

services:
  postgres:
    image: postgres:15
    environment:
      POSTGRES_DB: clavardo_dev
      POSTGRES_USER: clavardo_user
      POSTGRES_PASSWORD: clavardo_password
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U clavardo_user -d clavardo_dev"]
      interval: 5s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 5

volumes:
  postgres_data:
  redis_data:
```

### Development Docker Commands
```bash
# Start services
docker-compose up -d

# View logs
docker-compose logs -f

# Stop services
docker-compose down

# Reset data
docker-compose down -v
docker-compose up -d
```

## Development Scripts

### Setup Script
```bash
#!/bin/bash
# scripts/setup-dev-environment.sh

set -e

echo "🚀 Setting up Clavardo development environment..."

# Check prerequisites
check_requirements() {
    echo "📋 Checking prerequisites..."
    
    if ! command -v python3 &> /dev/null; then
        echo "❌ Python 3 is not installed"
        exit 1
    fi
    
    if ! command -v node &> /dev/null; then
        echo "❌ Node.js is not installed"
        exit 1
    fi
    
    if ! command -v docker &> /dev/null; then
        echo "❌ Docker is not installed"
        exit 1
    fi
    
    echo "✅ Prerequisites met"
}

# Setup Python environment
setup_python() {
    echo "🐍 Setting up Python environment..."
    cd backend
    
    if [ ! -d ".venv" ]; then
        python3 -m venv .venv
    fi
    
    source .venv/bin/activate
    pip install --upgrade pip
    pip install -r requirements.txt
    pip install -r requirements-dev.txt
    
    if [ ! -f ".env" ]; then
        cp .env.example .env
        echo "📝 Created .env file from template"
    fi
    
    cd ..
    echo "✅ Python environment ready"
}

# Setup Node.js projects
setup_nodejs() {
    echo "📦 Setting up Node.js projects..."
    
    echo "Installing admin dashboard dependencies..."
    cd admin-dashboard
    npm install
    cd ..
    
    echo "Installing widget dependencies..."
    cd widget
    npm install
    cd ..
    
    echo "✅ Node.js projects ready"
}

# Start database services
setup_database() {
    echo "🗄️ Setting up database services..."
    docker-compose up -d postgres redis
    
    echo "⏳ Waiting for database to be ready..."
    sleep 10
    
    cd backend
    source .venv/bin/activate
    alembic upgrade head
    python scripts/seed_test_data.py
    cd ..
    
    echo "✅ Database services ready"
}

# Main setup
main() {
    check_requirements
    setup_python
    setup_nodejs
    setup_database
    
    echo ""
    echo "🎉 Development environment setup complete!"
    echo ""
    echo "Next steps:"
    echo "1. Start all services: make dev-all"
    echo "2. Visit:"
    echo "   - Backend API: http://localhost:8000"
    echo "   - Admin Dashboard: http://localhost:3000"
    echo "   - Widget Demo: http://localhost:3001"
    echo ""
    echo "3. API Documentation: http://localhost:8000/api/docs"
}

main "$@"
```

### Test Data Seeding Script
```python
# backend/scripts/seed_test_data.py
"""
Seed script for development test data
"""

import asyncio
from sqlalchemy.ext.asyncio import AsyncSession
from app.core.database import get_db
from app.models.company import Company
from app.models.user import User
from app.models.bot import Bot
from app.models.lead import Lead

async def seed_test_companies():
    """Seed test companies for development"""
    async with AsyncSession() as db:
        # Test roofing company
        company1 = Company(
            name="Elite Roofing Solutions",
            industry="roofing",
            email="admin@eliteroofing.com",
            phone="(555) 123-4567",
            website="https://eliteroofing.com"
        )
        db.add(company1)
        
        # Test HVAC company
        company2 = Company(
            name="ProHVAC Services",
            industry="hvac",
            email="admin@prohvac.com",
            phone="(555) 987-6543",
            website="https://prohvac.com"
        )
        db.add(company2)
        
        await db.commit()
        
        # Create users for companies
        user1 = User(
            company_id=company1.id,
            email="admin@eliteroofing.com",
            name="John Admin",
            role="admin"
        )
        db.add(user1)
        
        user2 = User(
            company_id=company2.id,
            email="admin@prohvac.com", 
            name="Jane Manager",
            role="admin"
        )
        db.add(user2)
        
        await db.commit()
        
        # Create bots for companies
        bot1 = Bot(
            company_id=company1.id,
            name="Roofing Assistant",
            industry="roofing",
            prompt_template={"version": "1.0", "type": "roofing_qualifier"}
        )
        db.add(bot1)
        
        bot2 = Bot(
            company_id=company2.id,
            name="HVAC Assistant", 
            industry="hvac",
            prompt_template={"version": "1.0", "type": "hvac_qualifier"}
        )
        db.add(bot2)
        
        await db.commit()
        
        print("✅ Test data seeded successfully")

if __name__ == "__main__":
    asyncio.run(seed_test_companies())
```

## Debugging Guide

### Backend Debugging
1. **Use IDE debugger**: Set breakpoints in VS Code/Cursor
2. **Print debugging**: Use `print()` or `logger.debug()` statements
3. **API testing**: Use Postman or curl for endpoint testing
4. **Database inspection**: Use pgAdmin or direct psql commands

### Frontend Debugging
1. **Browser DevTools**: Use React Developer Tools
2. **Console logging**: Use `console.log()` for debugging
3. **Network tab**: Monitor API calls and responses
4. **Component debugging**: Use React DevTools Profiler

### AI System Debugging
1. **Conversation logs**: Check structured logs for AI decisions
2. **Prompt testing**: Test prompts in isolation
3. **Confidence scores**: Monitor confidence score distributions
4. **Provider fallbacks**: Test LLM provider fallback scenarios

## Performance Optimization

### Development Performance Tips
1. **Hot reloading**: Use `--reload` flag for FastAPI
2. **Selective testing**: Run specific test files during development
3. **Database optimization**: Use indexes for common queries
4. **Caching**: Implement Redis caching for expensive operations

### Monitoring During Development
1. **API response times**: Monitor endpoint performance
2. **Database query times**: Use query logging
3. **Memory usage**: Monitor Python and Node.js memory usage
4. **AI response times**: Track LLM provider response times

## Common Issues & Solutions

### Python Environment Issues
```bash
# Virtual environment activation issues
source backend/.venv/bin/activate

# Dependency conflicts
pip freeze > current_requirements.txt
pip uninstall -r current_requirements.txt -y
pip install -r requirements.txt
```

### Database Connection Issues
```bash
# Check database status
docker-compose ps

# Restart database
docker-compose restart postgres

# Check connection
psql -h localhost -U clavardo_user -d clavardo_dev
```

### Port Conflicts
```bash
# Check what's running on ports
lsof -i :8000
lsof -i :3000  
lsof -i :3001

# Kill processes if needed
kill -9 <PID>
```

### Node.js Issues
```bash
# Clear npm cache
npm cache clean --force

# Delete node_modules and reinstall
rm -rf node_modules package-lock.json
npm install
```
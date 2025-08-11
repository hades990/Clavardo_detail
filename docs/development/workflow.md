# Development Workflow

## Git Workflow & Branch Strategy

### Branch Structure
```
main (production)
├── staging (integration branch)
├── feature/roman-ai-orchestrator
├── feature/guilherme-api-integration
├── feature/chat-widget-v2
├── hotfix/urgent-security-patch
└── release/v1.2.0
```

### Development Flow
1. **Daily development**: Feature branches → `staging` branch
2. **Production releases**: `staging` → `main` branch (weekly/bi-weekly)
3. **Hotfixes**: `hotfix/*` → `main` → merge back to `staging`

### Branch Naming Conventions
- **Feature branches**: `feature/description-of-feature`
- **Bug fixes**: `bugfix/description-of-bug`
- **Hotfixes**: `hotfix/critical-issue-description`
- **Releases**: `release/v1.2.0`

## Pull Request Process

### PR Requirements
All code changes must go through pull requests with the following requirements:

1. **Code Review**: At least one approval from team member
2. **Tests**: All tests must pass
3. **Documentation**: Update relevant documentation
4. **Description**: Clear description of changes and reasoning

### PR Template
```markdown
## Pull Request Template

### Description
Brief description of changes made and why

### Type of Change
- [ ] Bug fix (non-breaking change which fixes an issue)
- [ ] New feature (non-breaking change which adds functionality)
- [ ] Breaking change (fix or feature that would cause existing functionality to not work as expected)
- [ ] Documentation update

### Testing
- [ ] Unit tests pass
- [ ] Integration tests pass
- [ ] Manual testing completed
- [ ] AI responses tested (if applicable)

### AI-Specific Checklist (for Roman's PRs)
- [ ] Prompt templates documented
- [ ] Agent behavior specified
- [ ] Fallback scenarios tested
- [ ] Performance benchmarks included
- [ ] Confidence score validation

### Integration Checklist (for Guilherme's PRs)
- [ ] Database migrations included
- [ ] API documentation updated
- [ ] Error handling implemented
- [ ] Security review completed
- [ ] Rate limiting considered

### Screenshots (if applicable)
Add screenshots or screen recordings for UI changes

### Additional Notes
Any additional information or context

### Reviewers
- @roman (for AI-related changes)
- @guilherme (for backend integration changes)
- Both for full-stack features
```

## Code Review Guidelines

### For Roman (AI-related PRs)

**Focus Areas:**
- **Architecture & Design**
  - Agent responsibilities clearly defined
  - Conversation flow logic documented
  - Fallback mechanisms implemented
  - Session state management handled correctly

- **Prompt Engineering**
  - Prompts are industry-appropriate
  - Template variables properly defined
  - Prompt versioning considered
  - Edge cases addressed in prompts

- **Performance & Reliability**
  - LLM fallback chain implemented
  - Response time limits set
  - Token usage optimized
  - Error handling comprehensive

- **Testing & Validation**
  - Unit tests cover agent logic
  - Confidence score validation
  - Mock AI responses for testing
  - Data extraction accuracy tests

### For Guilherme (Integration PRs)

**Focus Areas:**
- **API Design**
  - Endpoint specifications clear
  - Request/response models defined
  - Error responses standardized
  - Rate limiting implemented

- **Database Integration**
  - Migrations included and tested
  - Data validation implemented
  - Indexes optimized
  - RLS policies correct

- **Security**
  - Input validation comprehensive
  - Authentication required where needed
  - SQL injection prevention
  - File upload security

- **External Service Integration**
  - API calls have timeout handling
  - Retry logic implemented
  - Failure modes handled
  - Configuration externalized

## Development Process

### Daily Workflow
1. **Pull latest changes**: `git pull origin staging`
2. **Create feature branch**: `git checkout -b feature/your-feature-name`
3. **Make changes and commit**: Regular commits with clear messages
4. **Push and create PR**: Push branch and open pull request to `staging`
5. **Code review and merge**: Address feedback and merge when approved

### Commit Message Format
```
type(scope): description

[optional body]

[optional footer]
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, etc.)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks

**Examples:**
```bash
git commit -m "feat(ai): implement emergency detection in qualifier agent"
git commit -m "fix(api): resolve rate limiting issue in chat endpoint"
git commit -m "docs: update API documentation for lead endpoints"
```

## Code Standards & Quality

### Pre-commit Hooks
We use pre-commit hooks to enforce code quality:

```bash
# Install pre-commit hooks
pre-commit install

# Run hooks manually
pre-commit run --all-files
```

### Python Code Standards
- **Formatter**: Black with 88 character line length
- **Import sorting**: isort with Black-compatible settings
- **Linting**: flake8 and pylint
- **Type checking**: mypy for type hints

### JavaScript/TypeScript Standards
- **Formatter**: Prettier
- **Linting**: ESLint with TypeScript rules
- **Type checking**: TypeScript strict mode

### Code Quality Tools Configuration

#### Python (pyproject.toml)
```toml
[tool.black]
line-length = 88
target-version = ['py39']

[tool.isort]
profile = "black"
multi_line_output = 3

[tool.pylint]
max-line-length = 88
disable = ["C0114", "C0116"]

[tool.mypy]
python_version = "3.9"
warn_return_any = true
warn_unused_configs = true
disallow_untyped_defs = true
```

#### JavaScript/TypeScript (.eslintrc.js)
```javascript
module.exports = {
  extends: [
    'next/core-web-vitals',
    '@typescript-eslint/recommended',
    'prettier'
  ],
  rules: {
    '@typescript-eslint/no-unused-vars': 'error',
    '@typescript-eslint/explicit-function-return-type': 'warn',
    'prefer-const': 'error'
  }
}
```

## Release Process

### Version Management
We use semantic versioning (semver): `MAJOR.MINOR.PATCH`

- **MAJOR**: Breaking changes
- **MINOR**: New features (backward compatible)
- **PATCH**: Bug fixes (backward compatible)

### Release Checklist
1. **Code freeze**: All features merged to `staging`
2. **Testing**: Comprehensive testing in staging environment
3. **Documentation**: Update changelog and documentation
4. **Version bump**: Update version numbers
5. **Create release branch**: `git checkout -b release/v1.2.0`
6. **Final testing**: Last round of testing
7. **Merge to main**: Create PR from release branch to `main`
8. **Tag release**: `git tag v1.2.0`
9. **Deploy**: Automatic deployment via CI/CD
10. **Post-release**: Merge `main` back to `staging`

### Release Notes Template
```markdown
# Release v1.2.0

## New Features
- Feature 1: Description of new feature
- Feature 2: Another new feature

## Bug Fixes
- Fix 1: Description of bug fix
- Fix 2: Another bug fix

## Improvements
- Improvement 1: Description of improvement
- Improvement 2: Another improvement

## Breaking Changes (if any)
- Breaking change 1: Description and migration guide

## Migration Guide (if needed)
Instructions for upgrading from previous version
```

## Environment Workflows

### Development Environment
- **Purpose**: Individual developer work
- **Branch**: Any feature branch
- **Deployment**: Manual via `make dev-all`
- **Testing**: Unit tests and local integration tests

### Staging Environment  
- **Purpose**: Integration testing and feature validation
- **Branch**: `staging`
- **Deployment**: Automatic on push to `staging`
- **Testing**: Full test suite, manual QA testing
- **Access**: Internal team and stakeholders

### Production Environment
- **Purpose**: Live customer-facing application
- **Branch**: `main` only
- **Deployment**: Automatic on push to `main` (after staging validation)
- **Testing**: Smoke tests and monitoring
- **Access**: Public

## CI/CD Pipeline

### GitHub Actions Workflow
```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [main, staging]
  pull_request:
    branches: [main, staging]

jobs:
  test:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Set up Python
      uses: actions/setup-python@v4
      with:
        python-version: '3.9'
    
    - name: Install dependencies
      run: |
        python -m pip install --upgrade pip
        pip install -r requirements.txt
        pip install -r requirements-dev.txt
    
    - name: Run tests
      run: |
        pytest backend/tests/ --cov=backend --cov-report=xml
    
    - name: Upload coverage
      uses: codecov/codecov-action@v3

  deploy-staging:
    if: github.ref == 'refs/heads/staging'
    needs: test
    runs-on: ubuntu-latest
    
    steps:
    - name: Deploy to Staging
      run: |
        # Staging deployment commands

  deploy-production:
    if: github.ref == 'refs/heads/main'
    needs: test
    runs-on: ubuntu-latest
    
    steps:
    - name: Deploy to Production
      run: |
        # Production deployment commands
```

## Collaboration Guidelines

### Team Communication
- **Daily Updates**: Brief status updates in team chat
- **Weekly Sync**: Loom-recorded progress updates
- **Technical Discussions**: Use GitHub Issues for architectural decisions
- **Code Reviews**: Thorough reviews with constructive feedback
- **Problem Solving**: Collaborate on complex integration challenges

### Knowledge Sharing
- **Documentation**: Keep README files up-to-date for each component
- **Architecture Decisions**: Document significant decisions in ADRs
- **Code Comments**: Explain complex logic and business rules
- **Team Learning**: Share discoveries and best practices

### Conflict Resolution
1. **Discussion**: Start with team discussion
2. **Documentation**: Document different approaches
3. **Prototyping**: Build small proofs of concept if needed
4. **Decision**: Make decision and document reasoning
5. **Review**: Revisit decisions if new information emerges

## Development Best Practices

### Code Organization
- **Single Responsibility**: Each function/class has one clear purpose
- **DRY Principle**: Don't repeat yourself - extract common functionality
- **SOLID Principles**: Follow object-oriented design principles
- **Clean Code**: Write code that is easy to read and understand

### Error Handling
- **Comprehensive**: Handle all possible error scenarios
- **Logging**: Log errors with sufficient context for debugging
- **User Experience**: Provide helpful error messages to users
- **Recovery**: Implement graceful fallbacks where possible

### Performance Considerations
- **Database**: Optimize queries and use appropriate indexes
- **API**: Implement caching and rate limiting
- **Frontend**: Optimize bundle size and loading performance
- **Monitoring**: Track performance metrics and set up alerts

### Security Practices
- **Input Validation**: Validate all user inputs
- **Authentication**: Secure authentication and authorization
- **Data Protection**: Encrypt sensitive data
- **Dependency Management**: Keep dependencies up-to-date and secure
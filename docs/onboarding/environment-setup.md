# Development Environment Setup

## Digital Ocean VM Access

Since you'll be working on pre-configured Digital Ocean VMs, your development environment is already set up with all necessary tools and security measures.

## VM Environment Details

### Pre-installed Software
- **Python 3.9+** with virtual environment
- **Node.js 18+** with npm
- **Docker & Docker Compose** for services
- **PostgreSQL 13+** and Redis 6+
- **Git 2.30+** configured
- **VS Code/Cursor IDE** with extensions
- **Development tools** (Postman, debugging tools)

### Security Features
- **Code protection**: Git hooks prevent unauthorized repository pushes
- **Monitoring**: All git activity is logged and monitored
- **File restrictions**: Cannot copy code to external systems
- **Network access**: Full internet access for development needs

## Accessing Your Development Environment

### Initial VM Access
1. You'll receive your VM connection details via secure communication
2. Access methods provided:
   - **SSH access**: For command-line work
   - **VNC web access**: Full desktop environment via browser
   - **Remote desktop**: Direct desktop access if needed

### Connection Information
```bash
# SSH Access (provided individually)
ssh developer@your-vm-ip-address

# VNC Web Access
http://your-vm-ip:6080
# Password will be provided separately

# Remote Desktop
# Connection details provided individually
```

## First Login Setup

### 1. Verify Environment
```bash
# Check all required software is installed
python3 --version    # Should be 3.9+
node --version       # Should be 18+
docker --version     # Should be recent version
git --version        # Should be 2.30+

# Check services are running
docker-compose ps
```

### 2. Clone Repository
```bash
# Navigate to workspace
cd ~/workspace

# Clone the Clavardo repository
git clone https://github.com/yourusername/clavardo.git
cd clavardo

# Verify you can see the project structure
ls -la
```

### 3. Verify Development Environment
```bash
# Check Python virtual environment
cd backend
source .venv/bin/activate
python --version
pip list  # Should show all required packages

# Check Node.js environments
cd ../admin-dashboard
npm list  # Should show all installed packages

cd ../widget
npm list  # Should show all installed packages
```

### 4. Start Development Services
```bash
# Return to project root
cd ~/workspace/clavardo

# Start database services
docker-compose up -d postgres redis

# Verify services are running
docker-compose ps
```

### 5. Test the Complete Stack
```bash
# Start all development servers (in separate terminals or tmux)
make dev-all

# Or start individually:
# Terminal 1: Backend
make dev-backend

# Terminal 2: Admin Dashboard  
make dev-frontend

# Terminal 3: Widget Demo
make dev-widget
```

### 6. Verify Everything Works
- **Backend API**: http://localhost:8000/api/docs
- **Admin Dashboard**: http://localhost:3000
- **Widget Demo**: http://localhost:3001

## Development Workflow on VM

### Daily Development Process
1. **Start VNC session** (if not already connected)
   ```bash
   # If VNC isn't running, start it
   ~/start-vnc.sh
   ```

2. **Pull latest changes**
   ```bash
   cd ~/workspace/clavardo
   git pull origin staging
   ```

3. **Create feature branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

4. **Start development services**
   ```bash
   make dev-all
   ```

5. **Make your changes** using Cursor/VS Code
6. **Test your changes**
   ```bash
   make test
   ```

7. **Commit and push**
   ```bash
   git add .
   git commit -m "feat: description of your changes"
   git push origin feature/your-feature-name
   ```

8. **Create pull request** on GitHub

### Using the Cursor IDE

Your VM has Cursor IDE pre-installed and configured:

```bash
# Launch Cursor from terminal
cursor ~/workspace/clavardo

# Or use the desktop shortcut available in VNC
```

**Pre-configured features:**
- Python interpreter pointing to project virtual environment
- ESLint and TypeScript checking for frontend code
- Git integration for version control
- Debugging configurations for FastAPI and Next.js
- Extensions for Python, React, and database work

### Terminal Usage

**Recommended setup with tmux:**
```bash
# Start tmux session
tmux new-session -d -s clavardo

# Create windows for different services
tmux new-window -t clavardo:1 -n 'backend'
tmux new-window -t clavardo:2 -n 'frontend' 
tmux new-window -t clavardo:3 -n 'widget'
tmux new-window -t clavardo:4 -n 'general'

# Attach to session
tmux attach-session -t clavardo
```

## File and Code Management

### Permitted Activities
✅ **Full development access**
- Edit any project files
- Install packages and dependencies
- Use any development tools and websites
- Access documentation and Stack Overflow
- Test and debug code extensively

### Protected Activities  
🔒 **Code protection measures**
- Cannot push to unauthorized repositories
- Cannot download project code to local machines
- All git activity is monitored and logged
- File access is limited to the development VM

### Git Configuration
Your git is pre-configured with hooks that ensure:
- Only authorized repository pushes are allowed
- All commits are properly attributed
- Branch protection rules are enforced

```bash
# Your git config is already set up, but you can verify:
git config --list | grep user
# Should show your name and email

git config --list | grep remote
# Should show only the authorized Clavardo repository
```

## Environment Variables

### API Keys and Secrets
Your VM has development environment variables pre-configured:

```bash
# Check your environment variables
cd ~/workspace/clavardo/backend
cat .env

# Should include development keys for:
# - Database connections
# - Redis connection  
# - Development API keys for external services
# - Test credentials for Stripe, Twilio, etc.
```

**Note**: Production API keys are not available in development VMs for security.

## Troubleshooting

### Common Issues and Solutions

#### Services Not Starting
```bash
# Check Docker services
docker-compose ps
docker-compose logs

# Restart services if needed
docker-compose restart

# Check ports are available
netstat -tulpn | grep :8000
netstat -tulpn | grep :3000
netstat -tulpn | grep :3001
```

#### Git Issues
```bash
# If git hooks are causing issues
cd ~/workspace/clavardo
git status

# Check git configuration
git config --list

# Git activity is monitored, so all operations are logged
```

#### VNC/Desktop Issues
```bash
# Restart VNC if desktop becomes unresponsive
pkill -f x11vnc
~/start-vnc.sh

# Check VNC process
ps aux | grep vnc
```

#### Development Server Issues
```bash
# Check Python virtual environment
cd backend
source .venv/bin/activate
which python

# Check Node.js and npm
which node
which npm

# Restart development servers
make clean
make dev-all
```

### Getting Support

#### For Technical Issues:
1. **Check logs first**: `docker-compose logs` and application logs
2. **Document the issue**: Screenshot or copy error messages
3. **Create GitHub issue**: With `technical-support` label
4. **Contact team lead**: For urgent development blockers

#### For VM Access Issues:
1. **Connection problems**: Contact infrastructure team
2. **Performance issues**: Report VM resource constraints
3. **Security concerns**: Report any unusual system behavior

### Performance Optimization

#### VM Resource Usage
```bash
# Monitor resource usage
htop              # CPU and memory usage
df -h            # Disk space
free -h          # Memory usage
```

#### Development Performance Tips
- **Use tmux**: Manage multiple terminal sessions efficiently
- **Monitor processes**: Keep an eye on resource-heavy operations
- **Cache management**: Clear caches if experiencing slowdowns
- **Database optimization**: Use indexes appropriately during development

## Security Reminders

### What You Can Do
- Access any development websites and documentation
- Install development tools and browser extensions
- Use all IDE features and debugging tools
- Collaborate with team members through normal channels

### Code Protection
- The system automatically prevents unauthorized code extraction
- All development activity is logged for security compliance
- You can focus on development without worrying about restrictions
- Full access to development tools while maintaining code security

### Monitoring Awareness
- Git operations are logged for security auditing
- System maintains activity logs (not personal browsing)
- Monitoring is for code protection, not personal privacy
- You can develop normally - the system handles security automatically

This setup allows you to focus entirely on development while ensuring code security and intellectual property protection.
# Clavardo

AI-powered chatbot platform for service businesses that converts website visitors into qualified leads 24/7.

## Quick Start

```bash
# Clone and setup
git clone <repository-url>
cd clavardo
./scripts/setup-dev.sh

# Start development servers
make dev-all
```

## Services

- **Backend API**: http://localhost:8000 ([docs](http://localhost:8000/api/docs))
- **Admin Dashboard**: http://localhost:3000  
- **Widget Demo**: http://localhost:3001

## Project Structure

```
clavardo/
├── backend/             # FastAPI backend
├── admin-dashboard/     # Next.js admin interface  
├── widget/              # Vanilla JS chat widget
├── docs/                # Project documentation
├── scripts/             # Development scripts
└── tests/               # Test suites
```

## Development

See [Development Guide](./docs/development/) for detailed information.

```bash
make help               # Show all available commands
make setup              # Setup development environment
make dev-all            # Start all development servers
make test               # Run tests
```

## Team

- **Roman** - AI Lead (Orchestration & Core Architecture)
- **Guilherme** - Integration Lead (API & System Integration)

## Documentation

Complete documentation is available in the [`/docs`](./docs/) directory:

- [Team Onboarding](./docs/onboarding/)
- [System Architecture](./docs/architecture/) 
- [Development Workflow](./docs/development/)

## Tech Stack
- **Backend**: FastAPI, PostgreSQL, Python 3.9+
- **Frontend**: Next.js, TypeScript, Tailwind CSS
- **AI**: OpenAI GPT-4, Anthropic Claude
- **Infrastructure**: Vercel, Supabase
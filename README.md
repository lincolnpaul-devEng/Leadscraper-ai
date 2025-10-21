# LeadScraper AI - Automated Business Intelligence & Lead Generation Platform

## Core Concept
A B2B platform that automatically discovers, categorizes, and enriches business leads from location-based searches with intelligent website analysis.

## Key Features
- Location-based lead discovery - Search for businesses by segment, neighborhood, and city
- Smart URL categorization - Automatically identifies Facebook, Instagram, WhatsApp, and other social profiles
- Website intelligence - Crawls business websites to extract emails and contact information
- Google Sheets integration - Seamlessly exports structured lead data to spreadsheets
- Lead qualification - Categorizes leads by URL type and contact availability
- Batch processing - Handles multiple leads efficiently with rate limiting

## Technology Stack
- *Backend*: Python 3.11+ with FastAPI
- *Frontend*: React 18+ with TypeScript
- *Database*: PostgreSQL with SQLAlchemy
- *Task Queue*: Celery with Redis
- *Deployment*: Docker with Kubernetes
- *Cloud*: AWS/GCP/Azure (configurable)

## Project Structure


leadscraper-ai/
├── backend/                    # Python FastAPI backend
├── frontend/                   # React TypeScript frontend
├── docs/                       # Documentation
├── infrastructure/             # Infrastructure as Code
├── scripts/                    # Utility scripts
├── tests/                      # Test suites
├── requirements.md             # Technical requirements
├── project-structure.md        # Detailed folder structure
└── README.md                   # This file


### Backend Structure
- app/api/ - API routes and endpoints
- app/core/ - Configuration, security, database setup
- app/models/ - SQLAlchemy database models
- app/schemas/ - Pydantic data validation schemas
- app/services/ - Business logic and external integrations
- app/tasks/ - Celery background tasks

### Frontend Structure
- src/components/ - Reusable React components
- src/pages/ - Page-level components
- src/hooks/ - Custom React hooks
- src/services/ - API integration services
- src/store/ - Redux state management

For complete project structure details, see [project-structure.md](project-structure.md).

## Quick Start

### Prerequisites
- Python 3.11+
- Node.js 18+
- PostgreSQL 15+
- Redis 7+
- Docker & Docker Compose

### Development Setup
```bash
# Clone the repository
git clone <repository-url>
cd leadscraper-ai

# Start development environment
docker-compose up -d

# Backend setup
cd backend
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
alembic upgrade head

# Frontend setup
cd ../frontend
npm install
npm run dev
```


## API Documentation
- REST API endpoints available at /api/v1/
- Interactive API docs at /docs (Swagger UI)
- OpenAPI specification at /openapi.json

## Target Market
- Sales teams
- Marketing agencies
- Local service providers
- Business development professionals
- Real estate professionals

## Revenue Model
- Tiered subscription based on number of leads processed per month
- Enterprise plans with advanced filtering and API access
- Pay-per-lead model for occasional users

## Development

### Contributing
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests
5. Submit a pull request

### Testing
```bash
# Backend tests
cd backend
pytest

# Frontend tests
cd frontend
npm test
```


## Deployment
- See infrastructure/ directory for deployment configurations
- Supports Kubernetes, Docker Compose, and cloud platforms
- CI/CD pipelines configured in .github/workflows/

## Documentation
- [Technical Requirements](requirements.md)
- [Project Structure](project-structure.md)
- [API Documentation](docs/api/)
- [Development Guide](docs/development/)

## Unique Value Proposition
Combines location intelligence with automated website analysis to deliver fully enriched, categorized leads ready for sales outreach, eliminating manual research and data entry.

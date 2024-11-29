# fleXRP Wiki

Welcome to the fleXRP Wiki! This wiki serves as the central knowledge base for the fleXRP payment gateway project.

## Quick Navigation

- [Getting Started](#getting-started)
- [Architecture Overview](#architecture-overview)
- [Development Guide](#development-guide)
- [API Documentation](#api-documentation)
- [Deployment Guide](#deployment-guide)

## Getting Started

fleXRP is a comprehensive payment gateway that enables merchants to easily accept XRP payments. This section will help you get started with the project.

### Prerequisites

- Python 3.11+
- Docker
- Git
- XRP Testnet Account (for development)

### Local Development Setup

1. Clone the repository:
```bash
git clone https://github.com/fleXRPL/fleXRP.git
cd fleXRP
```

2. Install dependencies:
```bash
pip install -r requirements.txt
pip install -r requirements-dev.txt
```

3. Set up environment variables:
```bash
cp .env.example .env
# Edit .env with your configuration
```

## Architecture Overview

fleXRP follows a modular architecture designed for scalability and maintainability:

### Core Components

- **API Layer** (`/src/api/`)
  - RESTful endpoints
  - WebSocket connections
  - Authentication/Authorization

- **Core Services** (`/src/core/`)
  - Error handling
  - Monitoring
  - Metrics collection

- **Business Logic** (`/src/services/`)
  - Payment processing
  - Wallet management
  - Rate calculations

### Technology Stack

- **Backend**: Python/Flask
- **Database**: PostgreSQL
- **Caching**: Redis
- **Message Queue**: RabbitMQ
- **Frontend**: TailwindCSS

## Development Guide

### Code Structure

```
fleXRP/
├── docs/                   # Documentation
├── src/                    # Source code
│   ├── api/                # API implementation
│   ├── core/               # Core business logic
│   └── services/           # Service layer
├── tests/                  # Test suite
└── docker/                 # Docker configuration
```

### Testing

Run the test suite:
```bash
pytest
```

### Code Style

We follow PEP 8 guidelines and use:
- Black for code formatting
- Flake8 for linting
- MyPy for type checking

## API Documentation

### Available Endpoints

- `/api/v1/payments/` - Payment operations
- `/api/v1/wallet/` - Wallet management
- `/api/v1/rates/` - Exchange rates
- `/api/v1/webhooks/` - Webhook management

[Detailed API Documentation →](API-Documentation)

## Deployment Guide

### Production Deployment

1. Configure environment variables
2. Set up SSL certificates
3. Initialize database
4. Deploy using Docker Compose

[Detailed Deployment Guide →](Deployment-Guide)

## Contributing

Please read our [Contributing Guidelines](CONTRIBUTING.md) before submitting changes.

## Support

- [Open an Issue](https://github.com/fleXRPL/fleXRP/issues)
- [Discussion Forum](https://github.com/fleXRPL/fleXRP/discussions)

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

*This wiki is maintained by the fleXRP team. Last updated: Thu Nov 28th, 2024.*
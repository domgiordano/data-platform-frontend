# data-platform-frontend

Web interface for Azure Data Platform.

[Project Documentation Repo](https://github.com/domgiordano/data-platform-meta/tree/master)

## Overview

Next.js application providing:
- Document search interface
- Regulatory compliance dashboard
- Processing pipeline monitoring
- Data quality metrics

## Features

- **Semantic Search**: Vector & keyword search
- **Document Viewer**: PDF/DOCX preview
- **Filters**: Jurisdiction, risk type, date ranges
- **Dashboard**: Real-time processing metrics
- **Expert Review**: Validation workflow

## Tech Stack

- Next.js 14 with App Router
- TypeScript
- Tailwind CSS
- Azure AD authentication
- REST API integration

## Setup

### Prerequisites
```bash
Node.js >= 18
npm or yarn
```

### Local Development
```bash
npm install
cp .env.example .env.local
# Configure environment variables
npm run dev
```

### Testing
```bash
npm run test        # Unit tests
npm run test:e2e    # E2E tests
npm run lint        # Linting
```

## Deployment

GitHub Actions deploys on push:
- `develop` → Dev environment
- `staging` → Staging environment
- `main` → Production (manual approval)

Deployed to Azure Static Web Apps or App Service.

## Environment Variables

```env
NEXT_PUBLIC_API_URL=https://api.domain.com
NEXT_PUBLIC_SEARCH_ENDPOINT=https://search.domain.com
AZURE_AD_CLIENT_ID=xxx
AZURE_AD_TENANT_ID=xxx
```

## API Integration

Connects to:
- Backend API (FastAPI)
- Azure AI Search
- Azure AD for auth
- Application Insights

## Architecture

```
User → Next.js → API Gateway → Backend Services
                      ↓
                 Azure AI Search
```

# 🚀 AI-Powered Data Pipeline

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)
[![Python Version](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.109.0-009688.svg)](https://fastapi.tiangolo.com)
[![Code style: black](https://img.shields.io/badge/code%20style-black-000000.svg)](https://github.com/psf/black)

> **Production-ready end-to-end data pipeline with AI-powered transformations, guardrails, and human-in-the-loop approvals built on 12-factor agent principles.**

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [Architecture](#-architecture)
- [Tech Stack](#-tech-stack)
- [Prerequisites](#-prerequisites)
- [Quick Start](#-quick-start)
- [Installation](#-installation)
- [Configuration](#-configuration)
- [Usage](#-usage)
- [API Documentation](#-api-documentation)
- [Deployment](#-deployment)
- [Project Structure](#-project-structure)
- [Development](#-development)
- [Testing](#-testing)
- [Monitoring](#-monitoring)
- [Troubleshooting](#-troubleshooting)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🎯 Overview

This project implements a modern, AI-powered data engineering pipeline that combines traditional ETL capabilities with intelligent automation, quality checks, and human oversight. Built on [12-factor agent principles](https://github.com/humanlayer/12-factor-agents), it provides:

- **Intelligent Schema Discovery**: AI-powered schema inference and understanding
- **Quality Guardrails**: Automated data quality checks with configurable thresholds
- **AI Transformations**: Natural language to data transformation using LLMs
- **Human-in-the-Loop**: Approval workflows for sensitive operations
- **Full Observability**: Real-time monitoring, lineage tracking, and auto-documentation
- **Production-Ready**: Built for scale on GCP with proper error handling and recovery

### Why This Pipeline?

Traditional data pipelines require extensive manual coding for each transformation. This pipeline allows you to:

```bash
# Instead of writing complex PySpark code...
"Clean customer emails, deduplicate by customer_id, and enrich with geo data"

# The AI agent converts this to optimized Spark transformations automatically
```

---

## ✨ Key Features

### 🤖 AI-Powered Capabilities

- **Natural Language Transformations**: Describe transformations in plain English
- **Intelligent Schema Inference**: Automatically discover and validate data schemas
- **Smart Error Recovery**: LLM-powered error analysis and self-healing
- **Auto-Documentation**: Generate comprehensive pipeline documentation automatically

### 🛡️ Data Governance & Guardrails

- **PII Detection**: Automatic detection of sensitive data (SSN, credit cards, emails)
- **Quality Checks**: Configurable data quality rules with automatic enforcement
- **Volume Anomaly Detection**: Alert on unexpected data volume changes
- **Schema Evolution Guards**: Prevent breaking schema changes
- **Cost Estimation**: LLM cost tracking and budget enforcement

### 🔄 Pipeline Orchestration

- **Pause/Resume**: Checkpoint and resume pipelines at any stage
- **Event-Driven**: Trigger from Cloud Storage, Pub/Sub, APIs, or schedules
- **State Management**: Unified execution and business state in Postgres
- **Parallel Processing**: Distributed PySpark processing on Dataproc
- **Idempotent**: Safe to retry without side effects

### 👥 Human-in-the-Loop

- **Approval Workflows**: Review and approve high-stakes operations
- **Real-time Dashboard**: NextJS monitoring interface
- **Quality Alerts**: Human review when quality thresholds are breached
- **Audit Logging**: Complete lineage and decision tracking

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                          GCP Cloud Infrastructure                    │
└─────────────────────────────────────────────────────────────────────┘

┌──────────────┐      ┌──────────────┐      ┌──────────────┐
│Cloud Storage │─────>│   Pub/Sub    │─────>│Cloud Function│
│ (Triggers)   │      │   Topics     │      │  (Launcher)  │
└──────────────┘      └──────────────┘      └──────┬───────┘
                                                     │
                                                     ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      FastAPI Backend (Cloud Run)                     │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐             │
│  │ Schema Agent │  │ Quality Agent│  │ Transform    │             │
│  │              │  │              │  │ Orchestrator │             │
│  └──────────────┘  └──────────────┘  └──────────────┘             │
└────────────────────────────┬─────────────────────────────────────────┘
                             │
            ┌────────────────┴────────────────┐
            ▼                                  ▼
┌─────────────────────┐           ┌─────────────────────────┐
│  Cloud Dataproc     │           │   State Storage         │
│  (PySpark Cluster)  │           │                         │
│                     │           │  ┌──────────────────┐  │
│  • AI Transforms    │           │  │ Postgres (State) │  │
│  • Schema Inference │           │  │ Cloud SQL        │  │
│  • Quality Checks   │           │  └──────────────────┘  │
└─────────┬───────────┘           │                         │
          │                       │  ┌──────────────────┐  │
          │                       │  │ Redis (Cache)    │  │
          │                       │  │ Memorystore      │  │
          │                       │  └──────────────────┘  │
          │                       │                         │
          │                       │  ┌──────────────────┐  │
          │                       │  │ Pinecone/Weaviate│  │
          │                       │  │ (Vector DB)      │  │
          │                       │  └──────────────────┘  │
          │                       └─────────────────────────┘
          ▼
┌─────────────────────┐
│    BigQuery         │
│  (Data Warehouse)   │
└─────────────────────┘

┌─────────────────────────────────────────────────────────────────────┐
│                   NextJS Dashboard (Vercel)                          │
│  • Pipeline Monitoring  • Approval Queue  • Quality Metrics         │
└─────────────────────────────────────────────────────────────────────┘
```

### Pipeline Flow

1. **Ingestion**: Data arrives in Cloud Storage → Pub/Sub event → Cloud Function triggers pipeline
2. **Discovery**: Schema Discovery Agent infers schema using AI
3. **Validation**: Quality Check Agent validates data + Guardrails check for PII/anomalies
4. **Approval** (if needed): Pipeline pauses, sends notification, waits for human approval
5. **Transformation**: AI orchestrator determines and executes PySpark transformations
6. **Loading**: Transformed data loaded to BigQuery
7. **Documentation**: Auto-generated pipeline documentation saved

---

## 🛠️ Tech Stack

### Backend
- **FastAPI** (0.109.0) - High-performance async API framework
- **SQLAlchemy** (2.0) - ORM for Postgres state management
- **Pydantic** (2.5) - Data validation and settings
- **Python** (3.11+) - Core language

### Data Processing
- **PySpark** (3.5) - Distributed data processing
- **Cloud Dataproc** - Managed Spark clusters
- **BigQuery** - Data warehouse

### Storage & Caching
- **PostgreSQL** (15) - Event store and state management
- **Redis** (7) - Context window caching and rate limiting
- **Cloud Storage** - Data lake

### AI/ML
- **OpenAI GPT-4o** - Natural language understanding and transformations
- **Pinecone** / **Weaviate** - Vector database for embeddings
- **Vertex AI** (optional) - GCP's managed AI platform

### Frontend
- **NextJS** (14) - React framework for dashboard
- **Tailwind CSS** - Styling
- **TypeScript** - Type safety

### Infrastructure
- **Docker** - Containerization
- **Terraform** - Infrastructure as Code
- **GitHub Actions** - CI/CD
- **Cloud Run** - Serverless container hosting
- **Pub/Sub** - Event messaging

---

## 📦 Prerequisites

### Required Software

- **Python** 3.11 or higher
- **Node.js** 18+ and npm
- **Docker** 24+ and Docker Compose
- **Git**
- **gcloud CLI** ([Install](https://cloud.google.com/sdk/docs/install))
- **Terraform** 1.5+ (for infrastructure deployment)

### GCP Account Requirements

- Active GCP project with billing enabled
- Required APIs enabled (script provided)
- IAM permissions for:
  - Cloud SQL
  - Dataproc
  - BigQuery
  - Cloud Run
  - Cloud Storage
  - Pub/Sub

### API Keys

- **OpenAI API Key** ([Get one here](https://platform.openai.com/api-keys))
- **Pinecone API Key** (optional, for vector DB features)

---

## 🚀 Quick Start

### 1. Clone Repository

```bash
git clone https://github.com/your-org/ai-data-pipeline.git
cd ai-data-pipeline
```

### 2. Local Development Setup

```bash
# Copy environment template
cp .env.example .env

# Edit .env with your credentials
nano .env

# Start local infrastructure (Postgres + Redis)
docker-compose up -d

# Install backend dependencies
cd backend
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt

# Run database migrations
alembic upgrade head

# Start backend server
uvicorn app.main:app --reload
```

In a new terminal:

```bash
# Install and run frontend
cd frontend
npm install
npm run dev
```

### 3. Test the Pipeline

```bash
# Start a test pipeline
curl -X POST http://localhost:8000/api/v1/pipelines/start \
  -H "Content-Type: application/json" \
  -d '{
    "data_source": "gs://your-bucket/sample-data.csv"
  }'

# Response:
# {
#   "pipeline_id": "pipeline-a3f9e2c1",
#   "status": "started",
#   "data_source": "gs://your-bucket/sample-data.csv"
# }

# Check status
curl http://localhost:8000/api/v1/pipelines/pipeline-a3f9e2c1

# View in dashboard
open http://localhost:3000
```

---

## 💻 Installation

### Full Installation (Production)

#### 1. GCP Project Setup

```bash
# Set your project ID
export PROJECT_ID="your-gcp-project-id"
export REGION="us-central1"

# Authenticate
gcloud auth login
gcloud config set project $PROJECT_ID

# Enable required APIs
bash infrastructure/scripts/setup-gcp.sh
```

#### 2. Create Service Account

```bash
# Create service account
gcloud iam service-accounts create ai-pipeline-sa \
  --display-name="AI Pipeline Service Account"

# Grant necessary permissions
for role in \
  roles/dataproc.worker \
  roles/bigquery.dataEditor \
  roles/cloudsql.client \
  roles/storage.objectAdmin \
  roles/pubsub.publisher
do
  gcloud projects add-iam-policy-binding $PROJECT_ID \
    --member="serviceAccount:ai-pipeline-sa@$PROJECT_ID.iam.gserviceaccount.com" \
    --role="$role"
done

# Download credentials
gcloud iam service-accounts keys create credentials.json \
  --iam-account=ai-pipeline-sa@$PROJECT_ID.iam.gserviceaccount.com
```

#### 3. Deploy Infrastructure with Terraform

```bash
cd infrastructure/terraform

# Initialize Terraform
terraform init

# Review plan
terraform plan \
  -var="project_id=$PROJECT_ID" \
  -var="region=$REGION"

# Deploy
terraform apply \
  -var="project_id=$PROJECT_ID" \
  -var="region=$REGION"

# Note the outputs:
# - database_connection_name
# - redis_host
# - dataproc_cluster_name
```

#### 4. Configure Secrets

```bash
# Store OpenAI API key in Secret Manager
echo -n "your-openai-api-key" | gcloud secrets create openai-api-key \
  --data-file=- \
  --replication-policy="automatic"

# Grant access to service account
gcloud secrets add-iam-policy-binding openai-api-key \
  --member="serviceAccount:ai-pipeline-sa@$PROJECT_ID.iam.gserviceaccount.com" \
  --role="roles/secretmanager.secretAccessor"
```

#### 5. Deploy Backend to Cloud Run

```bash
cd backend

# Build and push Docker image
docker build -t gcr.io/$PROJECT_ID/ai-pipeline-backend:latest .
docker push gcr.io/$PROJECT_ID/ai-pipeline-backend:latest

# Get database connection from Terraform output
export DB_CONNECTION=$(terraform output -raw database_connection_name)
export REDIS_HOST=$(terraform output -raw redis_host)

# Deploy
gcloud run deploy ai-pipeline-backend \
  --image gcr.io/$PROJECT_ID/ai-pipeline-backend:latest \
  --region $REGION \
  --platform managed \
  --add-cloudsql-instances $DB_CONNECTION \
  --set-env-vars REDIS_URL=redis://$REDIS_HOST:6379 \
  --set-secrets OPENAI_API_KEY=openai-api-key:latest \
  --service-account ai-pipeline-sa@$PROJECT_ID.iam.gserviceaccount.com \
  --allow-unauthenticated \
  --memory 2Gi \
  --cpu 2 \
  --min-instances 1 \
  --max-instances 10

# Get backend URL
export BACKEND_URL=$(gcloud run services describe ai-pipeline-backend \
  --region $REGION \
  --format 'value(status.url)')

echo "Backend deployed at: $BACKEND_URL"
```

#### 6. Deploy Frontend

```bash
cd frontend

# Option A: Deploy to Vercel (Recommended)
npm install -g vercel
vercel --prod

# Option B: Deploy to Cloud Run
docker build -t gcr.io/$PROJECT_ID/ai-pipeline-frontend:latest .
docker push gcr.io/$PROJECT_ID/ai-pipeline-frontend:latest

gcloud run deploy ai-pipeline-frontend \
  --image gcr.io/$PROJECT_ID/ai-pipeline-frontend:latest \
  --region $REGION \
  --set-env-vars NEXT_PUBLIC_API_URL=$BACKEND_URL \
  --allow-unauthenticated
```

#### 7. Upload Spark Jobs

```bash
cd spark

# Create bucket for Spark jobs
gsutil mb -l $REGION gs://$PROJECT_ID-dataproc-jobs

# Upload jobs and dependencies
gsutil -m cp -r jobs/ gs://$PROJECT_ID-dataproc-jobs/
gsutil -m cp -r utils/ gs://$PROJECT_ID-dataproc-jobs/
gsutil cp requirements.txt gs://$PROJECT_ID-dataproc-jobs/
```

---

## ⚙️ Configuration

### Environment Variables

Create a `.env` file in the project root:

```bash
# Database
DATABASE_URL=postgresql://user:password@localhost:5432/pipeline_db
# Or for Cloud SQL:
# DATABASE_URL=postgresql://user:password@/pipeline_db?host=/cloudsql/PROJECT:REGION:INSTANCE

# Redis
REDIS_URL=redis://localhost:6379/0
# Or for Memorystore:
# REDIS_URL=redis://10.x.x.x:6379/0

# GCP
GCP_PROJECT_ID=your-project-id
GCP_REGION=us-central1
DATAPROC_CLUSTER=ai-pipeline-cluster
BIGQUERY_DATASET=data_warehouse

# AI Services
OPENAI_API_KEY=sk-...
ANTHROPIC_API_KEY=sk-ant-...  # Optional

# Vector Database (choose one)
PINECONE_API_KEY=your-pinecone-key
PINECONE_ENVIRONMENT=us-east1-gcp
# Or
WEAVIATE_URL=http://localhost:8080

# Application
LOG_LEVEL=INFO
ENVIRONMENT=development  # development | staging | production

# Frontend
NEXT_PUBLIC_API_URL=http://localhost:8000

# Feature Flags
ENABLE_AI_TRANSFORMATIONS=true
ENABLE_PII_DETECTION=true
ENABLE_AUTO_APPROVAL=false  # Require human approval for all operations
```

### Backend Configuration

Edit `backend/app/config.py`:

```python
class Settings(BaseSettings):
    # Quality thresholds
    QUALITY_THRESHOLD: float = 95.0  # Minimum quality score to proceed
    MAX_CONSECUTIVE_ERRORS: int = 3  # Max retries before human escalation

    # Cost controls
    MAX_LLM_COST_PER_PIPELINE: float = 5.0  # Dollars

    # Guardrails
    REQUIRE_APPROVAL_FOR_PII: bool = True
    REQUIRE_APPROVAL_FOR_SCHEMA_CHANGES: bool = True
    VOLUME_CHANGE_THRESHOLD: float = 50.0  # Percent change to trigger alert

    class Config:
        env_file = ".env"
```

### PySpark Configuration

Edit `spark/config/spark-defaults.conf`:

```conf
spark.executor.memory=4g
spark.driver.memory=2g
spark.executor.cores=2
spark.dynamicAllocation.enabled=true
spark.dynamicAllocation.minExecutors=2
spark.dynamicAllocation.maxExecutors=10
spark.sql.adaptive.enabled=true
```

---

## 📖 Usage

### Creating a Pipeline

#### Via API

```bash
curl -X POST $BACKEND_URL/api/v1/pipelines/start \
  -H "Content-Type: application/json" \
  -d '{
    "data_source": "gs://my-bucket/customer-data.csv",
    "transformation_request": "Clean emails, remove duplicates, and enrich with location data"
  }'
```

#### Via Python SDK

```python
import requests

response = requests.post(
    "http://localhost:8000/api/v1/pipelines/start",
    json={
        "data_source": "gs://my-bucket/customer-data.csv",
        "transformation_request": "Clean emails, remove duplicates, enrich with geo data"
    }
)

pipeline = response.json()
print(f"Pipeline started: {pipeline['pipeline_id']}")
```

#### Via Dashboard

1. Navigate to http://localhost:3000
2. Click "Create Pipeline"
3. Enter data source and transformation instructions
4. Click "Start Pipeline"

### Monitoring a Pipeline

```bash
# Get pipeline status
curl http://localhost:8000/api/v1/pipelines/{pipeline_id}

# Response:
{
  "pipeline_id": "pipeline-abc123",
  "status": "running",
  "current_stage": "transformation",
  "quality_score": 97.5,
  "requires_approval": false,
  "events": [
    {
      "event_type": "pipeline_started",
      "stage": "init",
      "timestamp": "2025-01-15T10:00:00Z"
    },
    {
      "event_type": "schema_discovered",
      "stage": "ingestion",
      "timestamp": "2025-01-15T10:01:30Z",
      "data": {
        "columns": 15,
        "confidence": 0.95
      }
    }
  ]
}
```

### Approving a Pipeline

When a pipeline requires approval (PII detected, quality issues, etc.):

```bash
# Approve
curl -X POST http://localhost:8000/api/v1/pipelines/{pipeline_id}/approve \
  -H "Content-Type: application/json" \
  -d '{
    "approved": true,
    "comments": "Reviewed PII masking approach, looks good"
  }'

# Reject
curl -X POST http://localhost:8000/api/v1/pipelines/{pipeline_id}/approve \
  -H "Content-Type: application/json" \
  -d '{
    "approved": false,
    "comments": "Need to exclude SSN column entirely"
  }'
```

### Advanced: Custom Guardrails

Add custom quality rules in `backend/app/guardrails/custom.py`:

```python
from app.guardrails.base import GuardrailCheck

class CustomBusinessRule(GuardrailCheck):
    def validate(self, data: pd.DataFrame) -> GuardrailResult:
        # Example: Revenue should never be negative
        negative_revenue = data[data['revenue'] < 0]

        if len(negative_revenue) > 0:
            return GuardrailResult(
                passed=False,
                severity="error",
                message=f"Found {len(negative_revenue)} rows with negative revenue",
                requires_approval=True,
                details=negative_revenue.to_dict('records')[:10]
            )

        return GuardrailResult(passed=True)
```

---

## 📡 API Documentation

### Authentication

Currently supports unauthenticated access. For production, implement JWT:

```python
from fastapi.security import HTTPBearer

security = HTTPBearer()

@app.post("/api/v1/pipelines/start")
async def start_pipeline(
    credentials: HTTPAuthorizationCredentials = Depends(security)
):
    # Verify JWT token
    verify_token(credentials.credentials)
```

### Endpoints

#### Start Pipeline
```http
POST /api/v1/pipelines/start
Content-Type: application/json

{
  "data_source": "gs://bucket/data.csv",
  "transformation_request": "Clean and deduplicate"
}

Response 200:
{
  "pipeline_id": "pipeline-abc123",
  "status": "started",
  "data_source": "gs://bucket/data.csv"
}
```

#### Get Pipeline Status
```http
GET /api/v1/pipelines/{pipeline_id}

Response 200:
{
  "pipeline_id": "string",
  "status": "running | paused | completed | failed",
  "current_stage": "string",
  "quality_score": 95.5,
  "requires_approval": false,
  "metadata": {},
  "events": []
}
```

#### List Pipelines
```http
GET /api/v1/pipelines?status=running&limit=10

Response 200:
{
  "pipelines": [],
  "total": 100,
  "page": 1
}
```

#### Approve Pipeline
```http
POST /api/v1/pipelines/{pipeline_id}/approve

{
  "approved": true,
  "comments": "Optional comments"
}

Response 200:
{
  "status": "approved"
}
```

#### Resume Pipeline
```http
POST /api/v1/pipelines/{pipeline_id}/resume

Response 200:
{
  "status": "resumed"
}
```

Full API docs available at: `http://localhost:8000/docs` (Swagger UI)

---

## 🚢 Deployment

### Production Deployment Checklist

- [ ] **Security**
  - [ ] Enable VPC for Cloud SQL, Redis, Dataproc
  - [ ] Configure IAM with least privilege
  - [ ] Rotate API keys monthly (use Secret Manager)
  - [ ] Enable Cloud Armor for DDoS protection
  - [ ] Configure SSL/TLS certificates

- [ ] **Monitoring**
  - [ ] Set up Cloud Monitoring dashboards
  - [ ] Configure alerting (email/Slack/PagerDuty)
  - [ ] Enable error reporting
  - [ ] Set up uptime checks
  - [ ] Configure budget alerts

- [ ] **Data Governance**
  - [ ] Configure BigQuery table expiration
  - [ ] Enable audit logging
  - [ ] Set up backup schedules (Cloud SQL, GCS)
  - [ ] Document data retention policies
  - [ ] GDPR compliance (if applicable)

- [ ] **Performance**
  - [ ] Enable Cloud CDN for frontend
  - [ ] Configure Dataproc autoscaling
  - [ ] Optimize BigQuery partitioning
  - [ ] Enable Redis persistence
  - [ ] Set up database connection pooling

### CI/CD Pipeline

GitHub Actions automatically:

1. **On Pull Request**:
   - Run linting (black, flake8, eslint)
   - Run unit tests
   - Run integration tests
   - Check test coverage (>80%)
   - Build Docker images

2. **On Merge to Main**:
   - Tag release
   - Build and push production images
   - Deploy to staging (auto)
   - Run smoke tests
   - Deploy to production (manual approval)

### Manual Deployment

```bash
# Tag release
git tag -a v1.0.0 -m "Release v1.0.0"
git push origin v1.0.0

# Deploy backend
cd backend
make deploy-production

# Deploy frontend
cd frontend
vercel --prod

# Deploy Spark jobs
cd spark
make upload-jobs

# Run database migrations
make migrate-production
```

---

## 📁 Project Structure

```
ai-data-pipeline/
├── backend/                    # FastAPI Backend
│   ├── app/
│   │   ├── __init__.py
│   │   ├── main.py            # FastAPI application
│   │   ├── config.py          # Configuration settings
│   │   ├── agents/            # AI Agents (12-Factor: Small, Focused)
│   │   │   ├── __init__.py
│   │   │   ├── schema_discovery.py
│   │   │   ├── quality_check.py
│   │   │   ├── transform_orchestrator.py
│   │   │   └── documentation.py
│   │   ├── guardrails/        # Data guardrails
│   │   │   ├── __init__.py
│   │   │   ├── base.py
│   │   │   ├── schema.py
│   │   │   ├── compliance.py  # PII detection
│   │   │   ├── volume.py      # Anomaly detection
│   │   │   ├── cost.py        # Cost controls
│   │   │   └── custom.py      # Custom rules
│   │   ├── models/            # Data models
│   │   │   ├── __init__.py
│   │   │   ├── pipeline.py    # SQLAlchemy & Pydantic models
│   │   │   └── events.py
│   │   ├── services/          # Business logic
│   │   │   ├── __init__.py
│   │   │   ├── state.py       # State management (Factor 5)
│   │   │   ├── llm.py         # LLM client (Factor 1 & 2)
│   │   │   ├── cache.py       # Redis caching (Factor 3)
│   │   │   └── spark_client.py
│   │   ├── api/               # API routes
│   │   │   ├── __init__.py
│   │   │   ├── pipelines.py
│   │   │   ├── approvals.py
│   │   │   └── health.py
│   │   ├── db/                # Database
│   │   │   ├── __init__.py
│   │   │   ├── postgres.py
│   │   │   └── redis.py
│   │   └── monitoring/        # Observability
│   │       ├── __init__.py
│   │       ├── telemetry.py
│   │       └── metrics.py
│   ├── tests/
│   │   ├── unit/
│   │   ├── integration/
│   │   └── conftest.py
│   ├── alembic/               # Database migrations
│   │   ├── versions/
│   │   └── env.py
│   ├── requirements.txt
│   ├── requirements-dev.txt
│   ├── Dockerfile
│   ├── Makefile
│   └── README.md
│
├── spark/                      # PySpark Jobs
│   ├── jobs/
│   │   ├── ai_transform.py    # AI-powered transformations
│   │   ├── schema_inference.py
│   │   ├── quality_check.py
│   │   └── load_bigquery.py
│   ├── utils/
│   │   ├── llm_spark_udf.py   # Spark UDFs with LLM
│   │   ├── vector_db.py       # Vector DB integration
│   │   └── helpers.py
│   ├── config/
│   │   └── spark-defaults.conf
│   ├── tests/
│   ├── requirements.txt
│   ├── Dockerfile
│   └── Makefile
│
├── frontend/                   # NextJS Dashboard
│   ├── app/
│   │   ├── page.tsx           # Main dashboard
│   │   ├── layout.tsx
│   │   ├── pipelines/
│   │   │   └── [id]/
│   │   │       └── page.tsx   # Pipeline detail
│   │   └── approvals/
│   │       └── page.tsx       # Approval queue
│   ├── components/
│   │   ├── PipelineCard.tsx
│   │   ├── PipelineGraph.tsx
│   │   ├── QualityMetrics.tsx
│   │   ├── EventTimeline.tsx
│   │   ├── ApprovalButton.tsx
│   │   └── SchemaTable.tsx
│   ├── lib/
│   │   └── api.ts             # API client
│   ├── public/
│   ├── styles/
│   ├── package.json
│   ├── tsconfig.json
│   ├── next.config.js
│   └── Dockerfile
│
├── infrastructure/             # Infrastructure as Code
│   ├── terraform/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   ├── outputs.tf
│   │   ├── providers.tf
│   │   ├── vpc.tf
│   │   ├── cloud_sql.tf      # Postgres
│   │   ├── redis.tf          # Memorystore
│   │   ├── dataproc.tf       # Spark cluster
│   │   ├── bigquery.tf       # Data warehouse
│   │   ├── cloud_run.tf      # Backend/Frontend
│   │   ├── pubsub.tf         # Event triggers
│   │   ├── storage.tf        # Cloud Storage
│   │   └── iam.tf            # Service accounts
│   └── scripts/
│       ├── setup-gcp.sh
│       ├── deploy.sh
│       └── teardown.sh
│
├── .github/
│   └── workflows/
│       ├── backend-ci.yml
│       ├── spark-ci.yml
│       ├── frontend-ci.yml
│       └── terraform-ci.yml
│
├── docs/                       # Documentation
│   ├── architecture.md
│   ├── api.md
│   ├── deployment.md
│   ├── development.md
│   └── troubleshooting.md
│
├── .env.example
├── .gitignore
├── docker-compose.yml          # Local development
├── Makefile                    # Project-level commands
├── LICENSE
└── README.md                   # This file
```

---

## 👨‍💻 Development

### Setup Development Environment

```bash
# Clone repository
git clone https://github.com/your-org/ai-data-pipeline.git
cd ai-data-pipeline

# Setup backend
cd backend
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
pip install -r requirements-dev.txt

# Setup pre-commit hooks
pre-commit install

# Setup frontend
cd ../frontend
npm install

# Start local services
cd ..
docker-compose up -d
```

### Code Style

We use:
- **Backend**: Black, isort, flake8, mypy
- **Frontend**: ESLint, Prettier
- **Pre-commit hooks**: Automatically format on commit

```bash
# Backend formatting
cd backend
black app/
isort app/
flake8 app/
mypy app/

# Frontend formatting
cd frontend
npm run lint
npm run format
```

### Database Migrations

```bash
# Create new migration
cd backend
alembic revision --autogenerate -m "Add new column"

# Apply migrations
alembic upgrade head

# Rollback
alembic downgrade -1
```

### Adding a New Agent

1. Create agent file: `backend/app/agents/my_agent.py`

```python
from app.models.pipeline import PipelineThread, PipelineEvent, EventType

class MyAgent:
    async def process(self, thread: PipelineThread) -> PipelineThread:
        # Your logic here

        # Add event
        thread.events.append(PipelineEvent(
            event_type=EventType.CUSTOM,
            stage="my_stage",
            timestamp=datetime.utcnow(),
            data={"result": "success"}
        ))

        return thread
```

2. Register in orchestrator: `backend/app/main.py`

```python
from app.agents.my_agent import MyAgent

# In run_pipeline()
if thread.current_stage() == "previous_stage":
    my_agent = MyAgent()
    thread = await my_agent.process(thread)
    await state_service.save_pipeline(thread)
```

3. Add tests: `backend/tests/unit/test_my_agent.py`

### Adding a Custom Guardrail

1. Create guardrail: `backend/app/guardrails/my_guardrail.py`

```python
from app.guardrails.base import GuardrailCheck, GuardrailResult

class MyGuardrail(GuardrailCheck):
    async def validate(self, thread: PipelineThread) -> GuardrailResult:
        # Your validation logic

        if issue_detected:
            return GuardrailResult(
                passed=False,
                severity="warning",
                message="Issue detected",
                requires_approval=True
            )

        return GuardrailResult(passed=True)
```

2. Add to pipeline: `backend/app/main.py`

```python
from app.guardrails.my_guardrail import MyGuardrail

my_guardrail = MyGuardrail()
result = await my_guardrail.validate(thread)
if not result.passed:
    # Handle failure
```

---

## 🧪 Testing

### Running Tests

```bash
# Backend unit tests
cd backend
pytest tests/unit -v

# Backend integration tests
pytest tests/integration -v

# With coverage
pytest tests/ -v --cov=app --cov-report=html

# Frontend tests
cd frontend
npm test
npm run test:coverage
```

### Test Structure

```python
# backend/tests/unit/test_pipeline.py

import pytest
from app.models.pipeline import PipelineThread
from app.services.state import PipelineStateService

@pytest.mark.asyncio
async def test_create_pipeline(db_session):
    """Test pipeline creation"""
    service = PipelineStateService(db_session)
    thread = await service.create_pipeline("test-123", "gs://bucket/data.csv")

    assert thread.pipeline_id == "test-123"
    assert len(thread.events) == 1
    assert thread.events[0].event_type == "pipeline_started"

@pytest.mark.asyncio
async def test_quality_check_pauses_on_low_score():
    """Test Factor 8: Quality check pauses pipeline on low score"""
    # Test implementation
```

### Mocking External Services

```python
# tests/conftest.py

import pytest
from unittest.mock import AsyncMock, patch

@pytest.fixture
def mock_openai():
    with patch('app.services.llm.OpenAI') as mock:
        mock.return_value.chat.completions.create = AsyncMock(
            return_value=MockResponse(
                choices=[MockChoice(message=MockMessage(content='{"intent": "done"}'))]
            )
        )
        yield mock
```

---

## 📊 Monitoring

### Metrics

Access metrics at `http://localhost:8000/metrics` (Prometheus format):

- `pipeline_started_total` - Total pipelines started
- `pipeline_completed_total` - Total pipelines completed
- `pipeline_failed_total` - Total pipelines failed
- `pipeline_duration_seconds` - Pipeline execution time histogram
- `pipeline_quality_score` - Current quality score gauge
- `llm_api_calls_total` - Total LLM API calls
- `llm_cost_dollars` - LLM cost in dollars

### Cloud Monitoring Dashboards

Pre-configured dashboards in `infrastructure/monitoring/`:

1. **Pipeline Overview**: Pipeline status, throughput, quality scores
2. **System Health**: CPU, memory, error rates, latency
3. **Cost Tracking**: LLM costs, infrastructure costs, cost per pipeline
4. **Data Quality**: Quality trends, violation types, approval rates

### Alerts

Configure in `infrastructure/monitoring/alerts.yaml`:

```yaml
alerts:
  - name: high_error_rate
    condition: error_rate > 5%
    duration: 5m
    severity: critical
    notification: pagerduty

  - name: low_quality_score
    condition: quality_score < 90
    duration: 10m
    severity: warning
    notification: slack

  - name: high_llm_cost
    condition: daily_llm_cost > $100
    severity: warning
    notification: email
```

### Logging

Structured logging to Cloud Logging:

```python
import logging
from google.cloud import logging as cloud_logging

# Setup
client = cloud_logging.Client()
client.setup_logging()

# Usage
logger = logging.getLogger(__name__)
logger.info(
    "Pipeline completed",
    extra={
        "pipeline_id": "pipeline-123",
        "duration": 120.5,
        "quality_score": 97.8
    }
)
```

View logs:

```bash
# Real-time logs
gcloud logging tail "resource.type=cloud_run_revision"

# Query logs
gcloud logging read \
  'resource.type="cloud_run_revision" AND severity="ERROR"' \
  --limit 50 \
  --format json
```

---

## 🔧 Troubleshooting

### Common Issues

#### Pipeline Stuck in "Running" State

**Symptoms**: Pipeline shows as running but no progress

**Solutions**:
1. Check Dataproc cluster status:
   ```bash
   gcloud dataproc clusters describe ai-pipeline-cluster --region us-central1
   ```

2. Check Spark job logs:
   ```bash
   gcloud dataproc jobs list --region us-central1
   gcloud dataproc jobs describe JOB_ID --region us-central1
   ```

3. Manually resume:
   ```bash
   curl -X POST http://localhost:8000/api/v1/pipelines/{id}/resume
   ```

#### Database Connection Errors

**Symptoms**: `sqlalchemy.exc.OperationalError`

**Solutions**:
1. Check Cloud SQL instance is running
2. Verify connection string in `.env`
3. Check firewall rules (VPC)
4. For Cloud Run, ensure `--add-cloudsql-instances` flag is set

```bash
# Test connection
gcloud sql connect INSTANCE_NAME --user=postgres
```

#### Redis Connection Timeout

**Symptoms**: `redis.exceptions.TimeoutError`

**Solutions**:
1. Check Memorystore instance status
2. Verify Redis host/port in `.env`
3. Check VPC connector configuration
4. Test connection:
   ```bash
   redis-cli -h REDIS_HOST ping
   ```

#### LLM API Rate Limits

**Symptoms**: `openai.error.RateLimitError`

**Solutions**:
1. Reduce concurrent pipelines
2. Implement exponential backoff (already built-in)
3. Upgrade OpenAI tier
4. Enable caching (Factor 3):
   ```python
   # In .env
   ENABLE_LLM_CACHING=true
   CACHE_TTL_SECONDS=3600
   ```

#### High BigQuery Costs

**Symptoms**: Unexpected BigQuery bills

**Solutions**:
1. Enable table partitioning:
   ```python
   # In spark job
   df.write \
     .format("bigquery") \
     .option("partitionField", "created_date") \
     .option("partitionType", "DAY") \
     .save()
   ```

2. Set query limits:
   ```python
   # In backend config
   MAX_BIGQUERY_BYTES_BILLED = 10 * 1024**3  # 10GB
   ```

3. Monitor with cost controls:
   ```bash
   # Set budget alert
   gcloud billing budgets create \
     --billing-account ACCOUNT_ID \
     --display-name "BigQuery Budget" \
     --budget-amount 500
   ```

### Debug Mode

Enable verbose logging:

```bash
# Backend
export LOG_LEVEL=DEBUG
uvicorn app.main:app --reload --log-level debug

# Spark
spark-submit \
  --conf spark.eventLog.enabled=true \
  --conf spark.eventLog.dir=gs://bucket/spark-events \
  jobs/ai_transform.py
```

### Getting Help

1. Check [GitHub Issues](https://github.com/your-org/ai-data-pipeline/issues)
2. Search [Stack Overflow](https://stackoverflow.com/questions/tagged/ai-data-pipeline)
3. Join our [Discord Community](https://discord.gg/your-invite)
4. Email support: support@your-org.com

---

## 🤝 Contributing

We welcome contributions! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for details.

### Development Workflow

1. **Fork the repository**
2. **Create a feature branch**:
   ```bash
   git checkout -b feature/amazing-feature
   ```

3. **Make your changes**:
   - Add tests for new features
   - Update documentation
   - Follow code style guidelines

4. **Run tests**:
   ```bash
   make test
   ```

5. **Commit with conventional commits**:
   ```bash
   git commit -m "feat: add amazing feature"
   ```

6. **Push and create PR**:
   ```bash
   git push origin feature/amazing-feature
   ```

### Commit Convention

We use [Conventional Commits](https://www.conventionalcommits.org/):

- `feat:` New feature
- `fix:` Bug fix
- `docs:` Documentation changes
- `test:` Adding tests
- `refactor:` Code refactoring
- `perf:` Performance improvements
- `chore:` Maintenance tasks

---

## 📄 License

This project is licensed under the Apache License 2.0 - see the [LICENSE](LICENSE) file for details.

### Third-Party Licenses

- FastAPI: MIT License
- PySpark: Apache 2.0
- NextJS: MIT License
- OpenAI: Proprietary (API usage subject to OpenAI Terms)

---

## 🙏 Acknowledgments

This project is built on the principles of [12-factor agents](https://github.com/humanlayer/12-factor-agents) by [@dexhorthy](https://github.com/dexhorthy).

Special thanks to:
- The FastAPI community
- Apache Spark contributors
- Google Cloud Platform
- OpenAI for GPT-4 API
- All our [contributors](https://github.com/your-org/ai-data-pipeline/graphs/contributors)

---

## 📞 Support & Contact

- **Documentation**: [docs.your-org.com](https://docs.your-org.com)
- **GitHub Issues**: [github.com/your-org/ai-data-pipeline/issues](https://github.com/your-org/ai-data-pipeline/issues)
- **Discord**: [discord.gg/your-invite](https://discord.gg/your-invite)
- **Email**: support@your-org.com
- **Twitter**: [@your_org](https://twitter.com/your_org)

---

## 🗺️ Roadmap

### Q1 2025
- [ ] Python SDK for pipeline management
- [ ] Airflow/Dagster integration
- [ ] Support for streaming data (Pub/Sub, Kafka)
- [ ] MLflow integration for model tracking

### Q2 2025
- [ ] Multi-cloud support (AWS, Azure)
- [ ] Advanced cost optimization
- [ ] Real-time data quality monitoring
- [ ] Auto-scaling improvements

### Q3 2025
- [ ] Data mesh architecture support
- [ ] Enhanced lineage visualization
- [ ] Collaborative notebooks integration
- [ ] Advanced security features (RBAC)

---

## ⭐ Star History

[![Star History Chart](https://api.star-history.com/svg?repos=your-org/ai-data-pipeline&type=Date)](https://star-history.com/#your-org/ai-data-pipeline&Date)

---

<div align="center">

**[⬆ Back to Top](#-ai-powered-data-pipeline)**

Made with ❤️ by the AI Data Pipeline Team

[Website](https://your-org.com) • [Documentation](https://docs.your-org.com) • [Blog](https://blog.your-org.com)

</div>

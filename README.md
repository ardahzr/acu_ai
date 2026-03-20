# ACU AI Chatbot

An AI-powered chatbot web application for Acibadem University, built with Django, PostgreSQL, and Ollama LLM.

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    Docker Network                        │
├─────────────────┬─────────────────┬────────────────────┤
│    webapp       │      db         │       llm          │
│   (Django)      │  (PostgreSQL)   │    (Ollama)        │
│   Port 8000     │   Port 5432     │   Port 11434       │
└─────────────────┴─────────────────┴────────────────────┘
```

## Tech Stack

- **Backend:** Django 5.x with Django REST Framework
- **Database:** PostgreSQL 15
- **LLM:** Ollama with Mistral 7B model
- **Containerization:** Docker & Docker Compose

## Quick Start

### Prerequisites

- Docker and Docker Compose installed
- At least 8GB RAM (for LLM)
- ~5GB disk space for the Mistral model

### Running the Application

1. Clone the repository:
```bash
git clone <repository-url>
cd acu_ai
```

2. Copy environment file:
```bash
cp .env.example .env
```

3. Start all services:
```bash
docker-compose up --build
```

4. Pull the LLM model (first time only):
```bash
docker exec -it acu_ollama ollama pull mistral:7b
```

5. Access the application:
- Chat Interface: http://localhost:8000
- Admin Panel: http://localhost:8000/admin
- API Health Check: http://localhost:8000/api/health/

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/chat/` | Send a message and get AI response |
| GET | `/api/sessions/` | List chat sessions |
| GET | `/api/health/` | Health check status |

## Project Structure

```
acu_ai/
├── docker-compose.yml      # Container orchestration
├── .env.example            # Environment template
├── webapp/
│   ├── Dockerfile          # Web app container
│   ├── requirements.txt    # Python dependencies
│   ├── manage.py           # Django CLI
│   ├── config/             # Django settings
│   ├── chat/               # Main chat application
│   ├── templates/          # HTML templates
│   └── static/             # CSS, JS files
└── docs/
    └── report.pdf          # Technical report
```

## Team

- ecosececo
- ardahzr
- omverv7

## Course

CSE 322 - Cloud Computing (Spring 2026)

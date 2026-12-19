# Kobra Full-Stack AI 1 — Full-Stack AI Integration Reference

This is a reference repository for how to integrate a **React/TypeScript frontend**, a **FastAPI backend**, **MongoDB persistence**, **Playwright browser automation**, and an **OpenAI GPT-4o evaluation pipeline** into a single full-stack AI application. It is part of the **Kobra series**, a set of tutorial-oriented repositories focused on programming best practices.

The application itself is an AI-driven platform for fetching, evaluating, and displaying images that match user-provided prompts. It is fully runnable, but its main purpose is educational: the code, architecture, and documentation are organized to show **how** the pieces fit together and **why** the decisions were made — from API design and typed contracts to background workflows, polling, structured AI output, containerization, and deployment.

<img src="https://img.shields.io/badge/React-v19.1.0-61DAFB?style=for-the-badge&logo=react&logoColor=white" alt="React v19.1.0" />
<img src="https://img.shields.io/badge/TypeScript-v5.2.2-007ACC?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript v5.2.2" />
<img src="https://img.shields.io/badge/FastAPI-v0.116.1-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI v0.116.1" />
<img src="https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.11+" />
<img src="https://img.shields.io/badge/MongoDB-v4.13.2-47A248?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB v4.13.2" />
<img src="https://img.shields.io/badge/Tailwind_CSS-v3.4.3-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="Tailwind CSS v3.4.3" />
<img src="https://img.shields.io/badge/Vite-v5.2.0-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite v5.2.0" />
<img src="https://img.shields.io/badge/Playwright-v1.54.0-2EAD33?style=for-the-badge&logo=playwright&logoColor=white" alt="Playwright v1.54.0" />
<img src="https://img.shields.io/badge/OpenAI-GPT--4o-412991?style=for-the-badge&logo=openai&logoColor=white" alt="OpenAI GPT-4o" />
<img src="https://img.shields.io/badge/Docker-latest-2CA5E0?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />

## What this reference demonstrates

- **Clear separation of concerns**: React UI → typed service layer → FastAPI routes → workflow orchestrator → specialized services (Pinterest, AI, database).
- **Typed contracts end to end**: TypeScript interfaces mirror API payloads; Pydantic models validate requests, responses, and AI structured output.
- **Structured AI integration**: GPT-4o multimodal evaluation constrained by a Pydantic schema, low temperature, explicit scoring rubric, and persisted explanations.
- **Config-as-data for AI agents**: model, system prompt, user prompt template, and temperature live in MongoDB (`agents` collection) and can be updated without redeploying code.
- **Reliable long-running workflows**: non-blocking API submission with background execution, progress persisted in the database, and frontend polling with resilience and cleanup.
- **Browser automation as a service**: Playwright isolated behind dedicated Pinterest service classes for session management, warm-up, scraping, and title enrichment.
- **Pragmatic frontend architecture**: reusable components, custom hooks, API and polling services, error boundary, loading states, and responsive/theme support.
- **Reproducible environments**: Dockerfiles and Compose configurations for local development and production, with environment variables kept out of code.
- **Documentation as part of the codebase**: focused docs in `docs/`, a release history, and an explicit considerations/production roadmap.

## About the application

A user submits a visual prompt such as "boho minimalist bedroom". The platform then runs a three-phase workflow:

1. **Pinterest warm-up (0–33%)** — searches for the prompt and engages with relevant pins to align Pinterest's recommendation feed.
2. **Image scraping (33–66%)** — collects pins from the personalized homepage/search and enriches them with titles and metadata.
3. **AI validation (66–100%)** — sends each image and its textual context to GPT-4o, which returns a structured match score, approval status, and explanation.

While the workflow runs, the React frontend shows live progress and logs. When it finishes, the user explores the results in a filterable gallery with AI scores and explanations.

### User flow

1. **Prompt Submission**: enter a visual prompt (with example suggestions and validation).
2. **Agent Progress**: follow warm-up → scraping → validation updates in real time.
3. **Image Review**: browse approved/disqualified pins, filter by status or minimum score, and inspect AI reasoning.

### How to study this repository

1. Read this README for the high-level architecture and best practices.
2. Follow the setup steps and run the stack with Docker Compose.
3. Read [docs/backend.md](docs/backend.md), [docs/frontend.md](docs/frontend.md), and [docs/deployment.md](docs/deployment.md) for layer-specific details.
4. Walk through the code in flow order: `backend/app/routes/main.py` → `backend/app/services/workflow/main.py` → `backend/app/services/pinterest/` → `backend/app/services/ai/evaluator.py` → `frontend/src/services/` → `frontend/src/components/`.

## Setup

### Requirements

- Docker and Docker Compose
- Node.js 18+ (for local development)
- Python 3.11+ (for local development)
- MongoDB instance (local or cloud)
- OpenAI API key
- Pinterest credentials (used by the Playwright scraper)

### Docker Compose

The project is containerized using Docker with separate services for the frontend and backend:

1. **Backend (FastAPI)**: runs on port `8000`, includes Google Chrome for Playwright
2. **Frontend (React + Vite)**: served via Node.js on port `3000`

```bash
cp .env.template .env
# Fill in the environment variables (see below)
docker-compose up --build
```

Access the application at http://localhost:3000 and the API Swagger docs at http://localhost:8000/docs.

### Environment Variables

Create a `.env` file in the project root with:

```env
OPENAI_API_KEY=your_openai_api_key
MONGODB_URL=your_mongodb_connection_string
MONGODB_DB_NAME=your_mongodb_dbname
PINTEREST_USERNAME=your_pinterest_username
PINTEREST_PASSWORD=your_pinterest_password
```

> Note: `backend/.env.example` and `.env.template` are provided as starting points. Check `backend/app/config.py` for the canonical variable names used by the backend.

### Run the app locally

**Backend:**

```bash
cd backend
pip install -r requirements.txt
uvicorn app.main:app --reload
```

**Frontend:**

```bash
cd frontend
npm install
npm run dev
```

### Scripts

The backend includes standalone scripts for Pinterest data collection and workflow execution.

#### Workflow script (recommended)

```bash
cd backend
# Setup agent configurations (run once)
python3 scripts/database.py --setup-agents

# Clear database before a new workflow (optional)
python3 scripts/database.py --clear

# Run complete workflow: Pinterest scraping + AI validation + export
python3 scripts/workflow.py
```

Configure the workflow in `scripts/workflow.py`:

```python
PINTEREST_PROMPT = "your visual prompt here"
NUM_IMAGES = 20
```

#### Pinterest script

```bash
cd backend
python3 scripts/pinterest.py "visual prompt" [num_images] [options]
```

Examples:

```bash
# Basic usage - scrape 10 images for "boho minimalist bedroom"
python3 scripts/pinterest.py "boho minimalist bedroom" 10

# Headless mode with custom output name
python3 scripts/pinterest.py "cozy interior" 15 --headless --output-name cozy_interior
```

Options:
- `--headless`: run the browser in headless mode
- `--output-name`: custom folder name for exports
- `--no-download`: skip image downloads, export only JSON metadata
- `--username`: Pinterest username (overrides env variable)
- `--password`: Pinterest password (overrides env variable)

Output:
- JSON metadata: `exports/warmup_prompt/warmup_prompt_metadata.json`
- Downloaded images: `exports/warmup_prompt/warmup_prompt_N.jpg`

#### Database management script

```bash
cd backend
# Interactive database management
python3 scripts/database.py

# Or use command line options
python3 scripts/database.py --clear          # Clear all collections
python3 scripts/database.py --setup-agents   # Setup AI agent configurations
python3 scripts/database.py --status         # Show database status
```

Features:
- **Setup AI Agents**: configure GPT-4o with optimized prompts and temperature settings
- **Clear Database**: remove all data from collections (prompts, sessions, pins, status, agents)
- **Database Status**: view collection counts and sample documents
- **Interactive Menu**: user-friendly interface for database operations

## Architecture

At a high level, the request path is:

```
React/TypeScript UI
        │  HTTP (JSON)
        ▼
FastAPI routes (/api/...)  ──►  WorkflowOrchestrator
                                      │
                 ┌────────────────────┼────────────────────┐
                 ▼                    ▼                    ▼
        Pinterest services       AI evaluator        Database layer
        (Playwright)             (GPT-4o)            (MongoDB via BaseDB)
                 │                    │                    │
                 └──────────── status, sessions, pins ────┘
                                      │
                         Frontend PollingService
```

The architecture is intentionally layered:

- **Routes** stay thin: parse/validate input with Pydantic, persist intent, schedule background work, and return quickly.
- **Services** own business logic: Pinterest automation, AI evaluation, and workflow orchestration.
- **Database classes** (`BaseDB` subclasses) own collection-specific queries, keeping Mongo access out of routes and UI concerns.
- **Frontend** mirrors this separation with typed API services, a polling service, hooks, and presentational components.

### Backend

The backend is a FastAPI-based system that orchestrates Pinterest scraping, AI validation, and real-time progress tracking through a three-phase workflow: warm-up, scraping, and validation.

Key technologies:
- **FastAPI + Python**: async framework with automatic OpenAPI documentation
- **MongoDB + pymongo**: document database for prompts, sessions, pins, progress, and agent configs
- **Playwright**: headless browser automation for Pinterest interaction
- **OpenAI GPT-4o + Pydantic AI**: multimodal AI evaluation with structured responses
- **Pydantic Settings**: centralized, environment-driven configuration

Backend structure:

```
backend/
├── app/
│   ├── config.py            # Environment configuration (Pydantic Settings)
│   ├── main.py              # FastAPI application entry point
│   ├── database/            # MongoDB data layer
│   │   ├── base.py          # BaseDB class with shared CRUD operations
│   │   ├── prompts.py       # PromptDB for user prompts
│   │   ├── sessions.py      # SessionDB for workflow stages
│   │   ├── pins.py          # PinDB for Pinterest images
│   │   ├── status.py        # StatusDB for progress tracking
│   │   └── agents.py        # AgentDB for AI configurations
│   ├── routes/              # API endpoints
│   │   └── main.py          # REST endpoints
│   └── services/            # Business logic
│       ├── pinterest/       # Pinterest automation
│       │   ├── session.py   # Browser/session lifecycle and login
│       │   ├── warmup.py    # Algorithm training
│       │   └── pins.py      # Image collection and enrichment
│       ├── ai/              # AI validation
│       │   └── evaluator.py # GPT-4o image analysis
│       └── workflow/        # Orchestration
│           └── main.py      # WorkflowOrchestrator
└── scripts/                 # Standalone utilities
    ├── workflow.py          # Complete workflow runner
    ├── database.py          # DB management / agent setup
    └── pinterest.py         # Direct Pinterest CLI
```

#### Three-phase workflow

1. **Pinterest warm-up (0–33%)**: train the algorithm by engaging with relevant pins
2. **Image scraping (33–66%)**: collect images from the personalized feed and search
3. **AI validation (66–100%)**: evaluate images with GPT-4o for prompt relevance

#### Real-time progress

- **StatusDB**: central progress tracking (0–100% with timestamped messages)
- **Polling architecture**: frontend polls `/api/prompts/{id}/status` every 2 seconds
- **Session tracking**: individual progress for warm-up, scraping, and validation phases

#### Database collections

- **prompts**: user visual prompts and overall status
- **sessions**: phase-specific progress (warm-up/scraping/validation)
- **pins**: Pinterest images with AI scores and classifications
- **status**: real-time workflow progress tracking
- **agents**: AI model configurations and prompts

> **Detailed documentation**: see [docs/backend.md](docs/backend.md) for the complete API reference, database schemas, service architecture, and configuration details.

### Frontend

Modern React + TypeScript frontend with a three-phase user experience.

Technologies:
- **React 19 + TypeScript**: modern React with type safety
- **Tailwind CSS**: utility-first styling with a custom design system
- **Lucide React**: icon library
- **Vite**: fast build tool and development server

Frontend structure:

```
frontend/
├── src/
│   ├── components/
│   │   ├── AgentProgress.tsx      # Real-time workflow progress with polling
│   │   ├── ErrorBoundary.tsx      # Error handling wrapper component
│   │   ├── HistorySidebar.tsx     # Hamburger menu with prompt history
│   │   ├── ImageReview.tsx        # Pin gallery with filtering and validation results
│   │   ├── LoadingSpinner.tsx     # Reusable loading animation component
│   │   ├── PromptSubmission.tsx   # Initial prompt input form
│   │   ├── ScoreBar.tsx           # AI match score visualization
│   │   ├── StatusBadge.tsx        # Status indicator badges
│   │   └── ThemeToggle.tsx        # Dark/light mode toggle
│   ├── services/
│   │   ├── api.ts                 # REST API service layer
│   │   └── polling.ts             # Polling service for real-time updates
│   ├── hooks/
│   │   └── useTheme.ts            # Custom hook for theme management
│   ├── types/
│   │   └── index.ts               # TypeScript interfaces and types
│   ├── App.tsx                    # Main application router and state
│   ├── App.css                    # Global application styles
│   ├── main.tsx                   # React entry point
│   └── index.css                  # Global CSS with Tailwind imports
├── components.json                # shadcn/ui component configuration
├── eslint.config.js               # ESLint configuration
├── tailwind.config.js             # Tailwind CSS configuration
├── tsconfig.json                  # TypeScript configuration
├── vite.config.ts                 # Vite build configuration
├── package.json                   # Dependencies and scripts
├── Dockerfile                     # Docker container configuration
└── index.html                     # HTML entry point
```

#### Real-time updates with polling

The frontend uses a polling-based architecture for real-time workflow progress updates:

**Polling service** (`src/services/polling.ts`):
- Polls `/api/prompts/{prompt_id}/status` every 2 seconds
- Converts API responses into a message format compatible with UI components
- Handles automatic cleanup when the workflow completes or fails
- Applies backoff on errors for robust failure handling

#### Design system

- **Glass-morphism effects** with backdrop blur and semi-transparent backgrounds
- **Gradient themes**: purple/pink for prompts, blue/indigo for progress, emerald for results
- **Smooth animations** and micro-interactions throughout
- **Responsive design** for desktop, tablet, and mobile

> **Detailed documentation**: see [docs/frontend.md](docs/frontend.md) for component and API integration details.

## Best practices in practice

This section maps the tutorial's principles to concrete places in the repository.

### Backend layering and data access

- `BaseDB` centralizes CRUD helpers (`create_one`, `get_many`, `update_by_id`, `delete_by_id`, etc.) while each collection gets its own typed-intent subclass (`PromptDB`, `PinDB`, ...). This avoids duplicated Mongo code and keeps collection-specific queries discoverable.
- `get_mongodb_client()` is wrapped in `lru_cache()` so the app reuses a single client.
- Routes validate input with Pydantic and return response models, so the API contract is explicit and generates accurate OpenAPI docs.
- Long-running scraping/AI work is scheduled with FastAPI `BackgroundTasks`; the POST endpoint returns a `prompt_id` immediately, and progress is tracked in MongoDB instead of in process memory.

### Structured AI evaluation

- `PinValidation` is a Pydantic model that constrains `match_score` to `0.0–1.0`, restricts `status` to `approved|disqualified`, and requires an `explanation`. The LLM cannot return free-form output that breaks the UI.
- Agent model, system prompt, user prompt template, and temperature are stored in MongoDB by `scripts/database.py --setup-agents`, making prompt/model tuning configurable data rather than hardcoded logic.
- The evaluator uses a low temperature (`0.3`) and an explicit rubric so scores are consistent across a batch.
- Every evaluation persists `match_score`, `status`, and `ai_explanation` next to the pin, preserving an audit trail for each decision.
- Image analysis sends both the actual image (`ImageUrl`) and textual metadata (title/description), demonstrating multimodal grounding.

### Reliable frontend integration

- `ApiService` centralizes HTTP calls and derives the API base URL from the current hostname, so the same build works in local development and Docker.
- `PollingService` encapsulates polling, listener subscriptions, deduplication of unchanged updates, and automatic stop when the workflow completes or errors.
- `ErrorBoundary` catches render errors and offers a retry path; loading and error states are handled explicitly in components.
- Shared TypeScript types in `src/types/index.ts` keep components, services, and API payloads aligned.

### Browser automation and orchestration

- Playwright details stay inside `services/pinterest/` (session, warm-up, pins), preventing scraper concerns from leaking into routes or AI code.
- `WorkflowOrchestrator` coordinates phases and emits progress updates/logs to MongoDB, while standalone scripts reuse the same service layer rather than duplicating logic.
- Title enrichment has a fallback path when a pin page does not expose the expected title element.

### Environment and deployment

- Configuration is read from environment variables via Pydantic Settings; `.env.template` and `backend/.env.example` document required values.
- Separate Docker Compose files cover local development (`docker-compose.yml`) and production with Nginx (`docker-compose.prod.yml`).
- The backend Docker image installs the Chromium dependencies needed by Playwright, making browser automation reproducible inside containers.

## Warm-up logic

The Pinterest scraping system implements a warm-up strategy to align the Pinterest algorithm with the target visual prompt before collecting data.

### Three-phase process

#### 1. Warm-up phase (`PinterestWarmup.feed_algorithm()`)

- **Purpose**: train Pinterest's recommendation algorithm to show relevant content
- **Strategy**: search for the target prompt and engage with 6 pins
- **Engagement types**:
  - **Pin viewing**: navigate to individual pin pages
  - **Heart reactions**: click the heart/react button
  - **Save pin**: click the save button
  - **Hover engagement**: simulate user interest through mouse interactions

```python
# Example warm-up for "boho minimalist bedroom"
1. Search: https://pinterest.com/search/pins/?q=boho+minimalist+bedroom
2. Engage with 6 pins: view → react with heart → return to search
3. Algorithm learns user preference for this aesthetic
```

#### 2. Scraping phase (`PinterestPins.scrape_feed()`)

- **Purpose**: collect pins from the now-personalized Pinterest feed
- **Strategy**: navigate to homepage feed (algorithm-curated content)
- **Data extraction**:
  - **Image URLs**: high-resolution Pinterest CDN links (736x preferred)
  - **Pin URLs**: direct links to Pinterest pin pages
  - **Descriptions**: cleaned alt text (removes "This may contain:" prefix)
  - **Metadata**: collection timestamps

#### 3. Title enrichment phase (`PinterestPins.enrich_with_titles()`)

- **Purpose**: extract detailed titles by visiting individual pin pages
- **Strategy**: navigate to each pin URL to access rich metadata
- **Target**: `<h1>` elements within `div[data-test-id="rich-pin-information"]`
- **Fallback**: graceful handling when titles aren't available

### Why warm-up works

- Pinterest personalizes the homepage feed based on recent interactions
- Heart reactions signal strong positive engagement
- Saving a pin reinforces the preference
- Multiple pin views in the same category reinforce the preference
- The 6-pin limit avoids triggering spam detection

Expected results:
- **Before warm-up**: generic/mixed content on homepage
- **After warm-up**: feed shows pins matching the target aesthetic
- **Validation**: higher match scores from AI evaluation

## Model choice

### OpenAI GPT-4o (multimodal)

**Selected model**: `gpt-4o` with multimodal capabilities for Pinterest image evaluation.

Why GPT-4o:
- **Multimodal analysis**: analyzes visual content and textual metadata together — both matter for evaluating Pinterest pins.
- **Visual understanding**: recognizes style and mood (e.g. "boho minimalist", "industrial modern"), color schemes, composition, and objects/settings mentioned in prompts.
- **Structured output via Pydantic AI**: returns guaranteed fields for match score (`0.0–1.0`), status (`approved`/`disqualified`), and explanation.
- **Cost-effective balance**: strong quality, fast responses, and reasonable cost for image + text analysis.

Configuration:
- **Temperature**: `0.3` for consistent, deterministic evaluations rather than creative responses.
- **System prompt**: optimized for Pinterest image evaluation with a scoring rubric:
  - `0.8–1.0`: excellent match
  - `0.6–0.79`: good match
  - `0.4–0.59`: partial match
  - `0.2–0.39`: poor match
  - `0.0–0.19`: no match

Alternative models considered:
- **GPT-4o-mini**: lower cost but reduced visual analysis quality
- **Claude 3.5 Sonnet**: good multimodal but less Pinterest-specific training
- **Gemini Pro Vision**: competitive but more complex safety filtering

## Release history

* **0.1** - First commit (project initialization)
* **0.2** - Frontend setup (React + TypeScript + Vite)
* **0.3** - Backend setup (FastAPI + Python)
* **0.4** - Docker Compose setup (containerization)
* **0.5** - Pydantic DB schemas (MongoDB collections)
* **0.6** - Pinterest scraper implementation (Playwright automation)
* **0.7** - Pinterest warm-up algorithm (feed personalization)
* **0.8** - Pinterest pin service (image collection)
* **0.9** - Main workflow orchestrator (three-phase process)
* **0.10** - Database class and workflow script (data persistence)
* **0.11** - Frontend UX improvements (modern UI design)
* **0.12** - Dark theme implementation (visual enhancements)
* **0.13** - AI evaluator integration (GPT-4o multimodal)
* **0.14** - Database migrations (schema updates)
* **0.15** - AI evaluation fixes (image validation)
* **0.16** - Pin scraping optimizations (data extraction)
* **0.17** - Image evaluator refinements (match scoring)
* **0.18** - Agents collection system (dynamic prompts)
* **0.19** - Status process implementation (progress tracking)
* **0.20** - Single prompt endpoint (API simplification)
* **0.21** - Docker scraper setup fixes (container optimization)
* **0.22** - WebSocket integration (real-time communication)
* **0.23** - WebSocket frontend implementation (live updates)
* **0.24** - Polling architecture migration (improved reliability)
* **0.25** - UX improvements (user experience enhancements)
* **0.26** - Prompt menu system (interactive prompts)
* **0.27** - Status fix (progress tracking refinements)
* **0.28** - Tech tags (technology badges)
* **0.29** - Title updates (documentation improvements)
* **0.30** - AWS setup (cloud deployment)
* **1.0** - Production deployment (AWS EC2 + Docker)

## Considerations

This project demonstrates how to connect web development with AI systems, focusing on the integration between a React/TypeScript frontend, FastAPI backend, AI services for content validation, web scraping automation, and MongoDB persistence with polling-based real-time updates. The main goal was to show how these technologies can work together in a cohesive full-stack application. I hope it represents the best tech available to date, though the scenario evolves very fast — for example, today Playwright may be excellent for scraping and browser automation, but tomorrow MCP technologies might evolve to a point where you can fully control browsers with natural language. We must always try our best to keep up!

Also, while this project covers the core integration patterns, a real startup showcase would benefit from additional production measures: tests and git hooks for better team workflow, separate repositories for frontend and backend with independent deployment pipelines, proper CORS and API key management, comprehensive user management with permission-based access control, and paid subscription models with usage tracking and billing integration.

## License

<img style="height:22px!important;margin-left:3px;vertical-align:text-bottom;" src="https://mirrors.creativecommons.org/presskit/icons/cc.svg?ref=chooser-v1" alt="Creative Commons" />
<img style="height:22px!important;margin-left:3px;vertical-align:text-bottom;" src="https://mirrors.creativecommons.org/presskit/icons/by.svg?ref=chooser-v1" alt="Attribution" />

Attribution 4.0 International (CC BY 4.0).

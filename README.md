# 🎯 WayPoint — Career Readiness & Adaptive AI Learning Path Recommender

<div align="center">

<img src="https://img.shields.io/badge/WayPoint-Career%20Readiness%20AI-6366f1?style=for-the-badge&logo=buffer&logoColor=white" alt="WayPoint Banner" />

**Navigating Modern Developer Journeys: From Diagnostic Skill Audits & Dynamic AI Curriculums to Industry-Ready Role Mastery.**

### 🌐 Live Demo: [https://waypointwp.vercel.app/](https://waypointwp.vercel.app/)
### ⚙️ Backend API: [https://waypoint-backend-4360.onrender.com/](https://waypoint-backend-4360.onrender.com/)

[![Live Demo](https://img.shields.io/badge/Live_Demo-waypointwp.vercel.app-6366f1?style=for-the-badge&logo=vercel&logoColor=white)](https://waypointwp.vercel.app/)
[![API Status](https://img.shields.io/badge/API_Status-Render_Live-46E3B7?style=for-the-badge&logo=render&logoColor=white)](https://waypoint-backend-4360.onrender.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)

[![React](https://img.shields.io/badge/React_18-20232A?style=flat-square&logo=react&logoColor=61DAFB)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite_5-646CFF?style=flat-square&logo=vite&logoColor=white)](https://vitejs.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_v3-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![Python](https://img.shields.io/badge/Python_3.11+-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI_v0.110-009688?style=flat-square&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy_ORM-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white)](https://www.sqlalchemy.org/)
[![Supabase](https://img.shields.io/badge/Supabase_PostgreSQL-3ECF8E?style=flat-square&logo=supabase&logoColor=white)](https://supabase.com/)
[![Groq Cloud AI](https://img.shields.io/badge/Groq_Cloud_AI-F55036?style=flat-square&logo=groq&logoColor=white)](https://groq.com/)
[![JWT Auth](https://img.shields.io/badge/JWT-Secure_Auth-black?style=flat-square&logo=jsonwebtokens&logoColor=white)](https://jwt.io/)

[Live Application](https://waypointwp.vercel.app/) • [API Endpoint](https://waypoint-backend-4360.onrender.com/) • [Swagger Docs](https://waypoint-backend-4360.onrender.com/docs) • [Report Bug](https://github.com/ShanuPrajapati12005/WayPoint/issues) • [Request Feature](https://github.com/ShanuPrajapati12005/WayPoint/issues)

</div>

---

## 📌 Executive Summary

Modern software engineering candidates face an overwhelming paradox: **unlimited tutorials, yet zero clarity on employability.** Aspiring developers routinely get trapped in *"Tutorial Hell"* — consuming static roadmaps that ignore their preexisting skills, provide no real-time pacing adjustments, and offer no tangible proof of career readiness.

**WayPoint** was built to turn ambition into measurable technical competency. It is a full-stack, AI-orchestrated career guidance and adaptive learning platform that diagnoses baseline skill levels, eliminates redundant learning, and synthesizes dynamic, milestone-driven technical roadmaps tailored to specific industry roles (such as Machine Learning Engineer, Full-Stack Developer, DevOps/Cloud Specialist, or Java Enterprise Architect).

### Core Pillars of WayPoint:
1. **Zero-Guesswork Diagnostic Profiling**: Conversational AI onboarding combined with anti-cheat, server-side evaluated multiple-choice diagnostics to benchmark baseline readiness.
2. **Adaptive LLM Curriculum Synthesis**: Deep integration with **Groq Cloud AI (`qwen/qwen3.8-27b`)** running low-latency inference to generate personalized node trees, module breakdowns, duration targets, and curated course links.
3. **Hierarchical Milestone & Module Tracking**: Multi-track persistence enabling learners to toggle individual granular sub-modules, dynamically unlocking parent milestones and recalculating skill mastery.
4. **Context-Aware AI Node Tutoring & Dynamic Adaptation**: On-demand AI mentoring pinned to specific roadmap milestones, allowing learners to recalibrate durations or adapt learning resources whenever they face blockers.
5. **Verifiable Readiness Metrics**: High-fidelity dashboard visualizing 90-day learning activity heatmaps, multi-axis skill radar charts, real-time readiness scorecards, XP reward loops, and persistent daily streaks.

---

## 🎯 Real-World Developer Scenarios (Use Cases)

```
┌────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                         THE WAYPOINT PIPELINE                                          │
│                                                                                                        │
│   Conversational Onboarding    Diagnostic Assessment      Groq AI Curriculum        Interactive Pacing  │
│    [Goal, Background, Time] ──► [Server-Graded Quiz] ──► [Personalized Roadmap] ──► [Modules & Heatmap]│
│                                                                                                        │
└────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

### 1. The Non-CS Graduate Pivoting to Machine Learning
* **Scenario**: A mathematics graduate with Python experience wants to transition into an applied Machine Learning Engineer role without starting from "Intro to Programming".
* **Friction**: Generic static roadmaps force them through months of basic syntax, while university courses move too slowly and lack modern cloud deployment skills.
* **WayPoint Flow**: The learner completes the conversational onboarding and takes the **Machine Learning Diagnostic Quiz**. WayPoint's server-side grading engine detects strong math foundations but gaps in PyTorch and Model Deployment. Groq LLM synthesizes a custom roadmap: Foundations are marked accelerated, and the core modules emphasize deep learning pipelines and production inference with curated industry resources.

### 2. Multi-Profile Technical Upskilling for Working Professionals
* **Scenario**: A Full-Stack MERN developer wants to explore Cloud & DevOps architectures in parallel without losing their active roadmap progress.
* **Friction**: Most learning management systems force a single linear track, wiping context when exploring new disciplines.
* **WayPoint Flow**: Through WayPoint's **Multi-Track Engine**, the engineer seamlessly creates an active DevOps track alongside their existing MERN profile. Each roadmap independently tracks normalized nodes, skill radars, and target milestones in PostgreSQL. Logging in from any device instantly re-hydrates all roadmaps with zero data loss.

### 3. Active Course-Correction: Node Adaptation When Blocked
* **Scenario**: A learner gets stuck on complex concepts like Kubernetes Pod Orchestration or Transformer Attention Mechanisms.
* **WayPoint Flow**: Instead of abandoning the course, the learner opens the milestone's dedicated **AI Tutor Panel**. The AI answers questions within the exact context of their target role. If more practice is required, clicking **"Adapt Node"** triggers Groq to dynamically re-synthesize that node's sub-modules into smaller micro-steps and curated alternative references.

---

## 🏗️ System Architecture & Data Flow

WayPoint follows an enterprise-grade decoupled client-server architecture with cloud-managed persistence and edge routing:

```mermaid
graph TD
    subgraph Client ["Frontend Client (React 18 + Vite)"]
        Landing["Landing & Hero Page"]
        AuthUI["Auth & OTP Reset UI"]
        OnboardUI["Conversational Onboarding"]
        RoadmapUI["Interactive Tree Roadmap & Node Inspector"]
        DashUI["Analytics Dashboard (Radar, Heatmap, XP, Streak)"]
        AppContext["AppContext (Multi-Track & State Hydration)"]
    end

    subgraph Edge ["Vercel Edge Platform"]
        VercelRouter["Edge Rewrites & SPA Routing (vercel.json)"]
    end

    subgraph Backend ["Backend API (FastAPI + Python 3.11 on Render)"]
        SecurityMiddleware["CORS Middleware + Strict Whitelisting"]
        AuthRouter["/api/auth (JWT, Bcrypt, Google Auth, SMTP OTP)"]
        OnboardRouter["/api/onboarding (LLM Chat & Profile Persist)"]
        AssessmentRouter["/api/assessment (Quiz Engine & Server-Side Grading)"]
        RoadmapRouter["/api/roadmap (Generator, Node/Module Patch, Adapt)"]
        UserRouter["/api/user (Profile, XP, Streak, 90-Day Heatmap)"]
        ChatRouter["/api/chat (Global AI Career Advisor)"]
        HealthEndpoint["/api/health (Uptime Monitoring Endpoint)"]
    end

    subgraph External ["Cloud Infrastructure & AI Layer"]
        GroqLLM["Groq Cloud AI (qwen/qwen3.8-27b Engine)"]
        SupabaseDB["Supabase PostgreSQL (Cloud Database via pg8000)"]
        CronJob["Cron-Job.org (10-Min Keep-Alive Heartbeat)"]
        SMTPService["Gmail SMTP Gateway (Password Reset OTPs)"]
    end

    Landing --> VercelRouter
    AuthUI --> VercelRouter
    RoadmapUI --> VercelRouter
    DashUI --> VercelRouter
    VercelRouter --> AppContext

    AppContext -->|Bearer JWT Requests| SecurityMiddleware
    SecurityMiddleware --> AuthRouter
    SecurityMiddleware --> OnboardRouter
    SecurityMiddleware --> AssessmentRouter
    SecurityMiddleware --> RoadmapRouter
    SecurityMiddleware --> UserRouter
    SecurityMiddleware --> ChatRouter
    SecurityMiddleware --> HealthEndpoint

    AuthRouter -->|SQLAlchemy ORM| SupabaseDB
    AuthRouter -->|Dispatch OTP| SMTPService
    AssessmentRouter -->|Store Quiz & Attempts| SupabaseDB
    RoadmapRouter -->|Denormalized & Normalized Sync| SupabaseDB
    RoadmapRouter -->|Prompt & Structured JSON Extraction| GroqLLM
    OnboardRouter -->|Conversational Streaming| GroqLLM
    ChatRouter -->|Inference Queries| GroqLLM
    UserRouter -->|Aggregate Events & Compute Streak| SupabaseDB

    CronJob -->|Periodic Ping (Keep-Alive)| HealthEndpoint
```

---

## 🔄 End-to-End Execution Sequence

The diagram below details how user diagnostic data transforms into an actionable, adaptive curriculum and real-time dashboard analytics:

```mermaid
sequenceDiagram
    autonumber
    actor Learner as Engineering Candidate
    participant UI as WayPoint Client (React)
    participant API as FastAPI Backend
    participant AI as Groq Cloud AI Engine
    participant DB as Supabase PostgreSQL
    participant Cron as Keep-Alive Cron

    Note over API,Cron: Keep-Alive daemon prevents Render cold-starts every 10 min
    Cron->>API: GET /api/health
    API-->>Cron: 200 OK (Service Active)

    Learner->>UI: Select Target Role (e.g., "Machine Learning")
    UI->>API: GET /api/assessment/quiz?target_role=ml
    API->>DB: Query quiz_questions (Options only, hidden correct index)
    DB-->>API: Return Sanitized Questions
    API-->>UI: Display Interactive Quiz

    Learner->>UI: Submit Diagnostic Answers
    UI->>API: POST /api/assessment/submit (Role, Answer Indices)
    API->>API: Grade Answers Server-Side (Compute Readiness Score: 0-100)
    API->>DB: Persist QuizAttempt
    API-->>UI: Return Diagnostic Scorecard

    Learner->>UI: Click "Generate Personalized Roadmap"
    UI->>API: POST /api/roadmap/generate (Role ID, Profile Context, Quiz Score)
    API->>AI: Execute Structured System Prompt + Curated Course Injection
    AI-->>API: Stream JSON Structure (Nodes, Modules, Duration, Skills)
    API->>API: Validate via Pydantic & extract_json() Parser
    API->>DB: Upsert denormalized Roadmap + Normalized RoadmapNodes & Skills
    API-->>UI: Render Interactive Node Hierarchy

    Learner->>UI: Mark Module as Completed
    UI->>API: PATCH /api/roadmap/{id}/nodes/{node}/modules
    API->>DB: Check sibling modules (Derive parent node status)
    API->>DB: Increment normalized Skill levels
    API->>DB: Insert ProgressEvent (Timestamp, NodeKey, Status)
    API-->>UI: Updated Skill Metrics

    Learner->>UI: Navigate to Dashboard
    UI->>API: GET /api/user/profile
    API->>DB: Aggregate completed nodes across all tracks (150 XP per node)
    API->>DB: Process 90-day daily ProgressEvents (Streak & Heatmap)
    API-->>UI: Render Radar Chart, Daily Heatmap & Dynamic Streak
```

---

## 💡 Engineering Highlights & Technical Design Decisions

| Architectural Area | Implementation Detail | Engineering Rationale |
| :--- | :--- | :--- |
| **Deterministic AI & Anti-Hallucination** | Regex parser `strip_think_tags()` + dual-pass `extract_json()` + Pydantic v2 schemas | Ensures 100% deterministic JSON schemas from reasoning LLMs, stripping out verbose internal chain-of-thought tokens while guaranteeing frontend parser safety. |
| **Curated Curriculum Injection** | In-memory `backend/data/courses.json` resource binding | Prevents AI hallucination of defunct learning links by injecting verified, high-quality Coursera, Udemy, and official documentation URLs directly into prompts. |
| **Multi-Tier Fallback Resilience** | Rule-based generator + static `fallbacks.json` | If Groq API rate limits or network degradation occurs, the system seamlessly falls back to pre-compiled, vetted roadmaps without user disruption. |
| **Pure-Python Database Driver** | `postgresql+pg8000://` connection protocol | Eliminates native C-extension compilation failures (`psycopg2-binary` issues) on lightweight container runtimes like Render and Linux edge environments. |
| **Serverless Keep-Alive Heartbeat** | Automated 10-minute HTTP ping via `cron-job.org` targeting `/api/health` | Eliminates Render free-tier 50-second cold-start latency, ensuring sub-second response times for live interviews and user demos. |
| **Multi-Track State Re-Hydration** | `reloadAfterLogin()` context pipeline + localStorage JWT synchronization | Solves SPA route switching state wipes by forcing a fresh, synchronized re-fetch of all active and completed roadmaps immediately upon authentication. |
| **Hierarchical Module Completion Gating** | Backend validation preventing parent node completion until all child modules pass | Guarantees authentic progress tracking; learners cannot "cheat" parent node completion without verifying underlying micro-skills. |
| **Edge SPA Route Rewrite Rules** | Declarative `vercel.json` edge rewrite pattern | Guarantees zero 404 errors when refreshing or deep-linking to nested client routes (`/dashboard`, `/roadmap`, `/skillcheck`). |
| **Sanitized Multi-Origin CORS** | Origin stripping (eliminating trailing slashes) + dynamic local development whitelists | Prevents browser preflight rejections across local Vite instances (`5173`, `5174`, `5180`) and production Vercel origins. |

---

## 🛠️ Complete Tech Stack

### Frontend Architecture
* **Library & Runtime**: [React 18](https://react.dev/) (Hooks, Context API, Suspense)
* **Build Tool**: [Vite 5](https://vitejs.dev/) with Rollup bundler & fast HMR
* **Styling & Design System**: [Tailwind CSS v3](https://tailwindcss.com/) with `@tailwindcss/typography` & [shadcn/ui](https://ui.shadcn.com/) primitives
* **Data Visualization**: [Recharts](https://recharts.org/) (Multi-axis Radar charts, Responsive containers)
* **Animations**: [Framer Motion](https://www.framer.com/motion/) (Smooth page transitions, collapsible accordions, progress counters)
* **Icons**: [Lucide React](https://lucide.dev/) (Feather icon set)
* **Routing**: [React Router DOM v6](https://reactrouter.com/) (Protected auth wrappers, dynamic track routing)

### Backend Architecture
* **Framework**: [FastAPI](https://fastapi.tiangolo.com/) (Python 3.11+ high-performance asynchronous web framework)
* **ORM & Database Modeling**: [SQLAlchemy 2.0](https://www.sqlalchemy.org/) with declarative base models
* **Database Driver**: [pg8000](https://github.com/tlocke/pg8000) (Pure-Python PostgreSQL client)
* **Validation & Schemas**: [Pydantic v2](https://docs.pydantic.dev/) (Type validation, request parsing, serialization)
* **Authentication**: [PyJWT](https://pyjwt.readthedocs.io/) (HMAC-SHA256 signed tokens) & [Passlib](https://passlib.readthedocs.io/) (Bcrypt password hashing)
* **Email System**: Python `smtplib` + MIME multipart email compiler for OTP delivery
* **Server Runtime**: [Uvicorn](https://www.uvicorn.org/) (Lightning-fast ASGI server)

### Cloud Services & Database
* **Database**: [Supabase](https://supabase.com/) (Cloud-hosted PostgreSQL with row indexing)
* **AI Provider**: [Groq Cloud](https://groq.com/) (Ultra-fast LPU inference hosting `qwen/qwen3.8-27b`)
* **Frontend Hosting**: [Vercel](https://vercel.com/) (Edge CDN with automated Git deployments)
* **Backend Hosting**: [Render](https://render.com/) (Managed containerized Python Web Service)
* **Uptime Monitoring**: [Cron-Job.org](https://cron-job.org/) (Heartbeat keeping Render instances warm)

---

## 📊 Database Schema & Entity Relationships

The relational architecture ensures full separation between user profiles, denormalized roadmap caches, normalized skill nodes, quiz evaluations, and audit progress streams:

```mermaid
erDiagram
    USERS ||--o{ ROADMAPS : "generates / owns"
    USERS ||--o{ QUIZ_ATTEMPTS : "completes"
    USERS ||--o{ PROGRESS_EVENTS : "triggers"
    USERS ||--o{ EVIDENCE : "submits"
    ROADMAPS ||--o{ ROADMAP_NODES : "decomposes into"
    ROADMAPS ||--o{ SKILLS : "tracks progress on"
    ROADMAPS ||--o{ PROGRESS_EVENTS : "logs"

    USERS {
        uuid id PK "generate_uuid()"
        string email UK "Indexed"
        string password_hash
        string name
        string target_role
        string skill_level "beginner | intermediate | advanced"
        integer weekly_time_hours "Default 6"
        string learning_style
        string past_experience
        string career_goals
        json detailed_context "Nullable"
        boolean is_onboarded "Default false"
        timestamp created_at
        timestamp updated_at
    }

    ROADMAPS {
        uuid id PK "generate_uuid()"
        uuid user_id FK "Indexed"
        string role_id "ml | mern | devops | java"
        string label "e.g. Machine Learning Engineer"
        string status "active | completed"
        json node_map "Denormalized node tree"
        json skill_data "Snapshot array"
        json reasoning "Per-node reasoning"
        timestamp created_at
        timestamp updated_at
    }

    ROADMAP_NODES {
        uuid id PK "generate_uuid()"
        uuid roadmap_id FK "Indexed"
        string node_key "f1, f2, d1, m1..."
        string title
        string status "not_started | in_progress | completed"
        integer match "Match percentage"
        string duration "e.g. 2 weeks"
        string stage "learn | build | master"
        integer order_index
        text reason
        text prereq
        text time_fit
    }

    SKILLS {
        uuid id PK "generate_uuid()"
        uuid roadmap_id FK "Indexed"
        string skill "Skill Name"
        integer current "Current level (0-10)"
        integer target "Target level (0-10)"
    }

    QUIZ_QUESTIONS {
        uuid id PK "generate_uuid()"
        string role_id "Indexed"
        text q "Question text"
        json options "4 Multiple Choice Options"
        integer correct_index "Hidden from client"
        integer order_index
    }

    QUIZ_ATTEMPTS {
        uuid id PK "generate_uuid()"
        uuid user_id FK "Indexed"
        string role_id
        json answers "Selected indices array"
        integer readiness_score "0 to 100"
        integer correct_count
        integer total_count
        timestamp created_at
    }

    PROGRESS_EVENTS {
        uuid id PK "generate_uuid()"
        uuid user_id FK "Indexed"
        uuid roadmap_id FK
        string node_key
        string new_status
        timestamp created_at "Indexed for Heatmap"
    }

    EVIDENCE {
        uuid id PK "generate_uuid()"
        uuid user_id FK "Indexed"
        uuid roadmap_id FK "Indexed"
        string node_key
        string type "github | certificate | demo"
        string title
        string url
        boolean verified "Default false"
        timestamp created_at
    }
```

---

## 🔌 REST API Specification

All authenticated endpoints require an `Authorization: Bearer <JWT>` header.

### 🔐 Authentication (`/api/auth`)
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/signup` | Public | Register new user with email, name, and bcrypt hashed password |
| `POST` | `/api/auth/login` | Public | Authenticate credentials and return signed 7-day JWT token |
| `POST` | `/api/auth/google` | Public | Sign in or register seamlessly using Google OAuth credentials |
| `POST` | `/api/auth/forgot-password` | Public | Dispatches a 6-digit verification OTP to the user's registered email |
| `POST` | `/api/auth/reset-password` | Public | Validates OTP and updates password hash |

### 🧭 Onboarding & Profiling (`/api/onboarding`)
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/onboarding/chat` | **Protected** | Multi-turn conversational AI identifying career goals and learning pacing |
| `POST` | `/api/onboarding/confirm` | **Protected** | Persists finalized target role, weekly hours, and background into User profile |

### 📝 Diagnostic Assessment (`/api/assessment`)
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/assessment/quiz` | Public | Retrieves role-specific diagnostic quiz (correct answer indices stripped) |
| `POST` | `/api/assessment/submit` | **Protected** | Grades quiz server-side, calculates readiness score (0-100), logs attempt |

### 🗺️ Adaptive Roadmap Management (`/api/roadmap` & `/api/roadmaps`)
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/roadmaps/list` | **Protected** | Fetch all active and completed roadmap tracks for the authenticated user |
| `POST` | `/api/roadmap/generate` | **Protected** | Calls Groq LLM to synthesize a personalized, milestone-driven curriculum |
| `PATCH`| `/api/roadmap/{track_id}/nodes/{node_id}` | **Protected** | Update node status, validate completion rules, and record progress events |
| `PATCH`| `/api/roadmap/{track_id}/nodes/{node_id}/modules` | **Protected** | Toggle individual sub-module, auto-deriving parent node completion |
| `PATCH`| `/api/roadmap/{track_id}/nodes/{node_id}/modules/all` | **Protected** | Batch update all sub-modules under a node |
| `POST` | `/api/roadmap/{track_id}/nodes/{node_id}/chat` | **Protected** | Context-aware AI tutoring for a specific technical milestone |
| `POST` | `/api/roadmap/{track_id}/nodes/{node_id}/adapt` | **Protected** | Dynamically adapts milestone duration and micro-modules if learner is blocked |
| `DELETE`| `/api/roadmap/{track_id}` | **Protected** | Delete or archive a roadmap track |

### 📊 Analytics & Profile (`/api/user`)
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/user/profile` | **Protected** | Returns profile info, computed XP (150 XP/node), streak, and 90-day heatmap |

### 💬 Global AI Career Advisor (`/api/chat`)
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/chat/general` | Public | Global AI career mentor for general software engineering & interview prep |

### 🩺 System Health & Heartbeat
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/` | Public | Root service health check and version payload |
| `GET` | `/api/health` | Public | Dedicated keep-alive endpoint polled every 10 min by Cron-Job.org |

---

## 📂 Repository Directory Layout

```
HCL_WayPoint/
├── backend/                        # FastAPI Python Backend Application
│   ├── core/                       # Core configuration & authentication
│   │   ├── auth.py                 # JWT token creation, password hashing, dependencies
│   │   └── config.py               # Environment configuration & Groq model settings
│   ├── data/                       # Ground-truth AI data & fallbacks
│   │   ├── courses.json            # Curated course links for hallucination prevention
│   │   └── fallbacks.json          # Pre-compiled fallback roadmaps for 100% uptime
│   ├── db/                         # Database connection & SQLAlchemy schemas
│   │   ├── database.py             # PostgreSQL session maker with pg8000 driver
│   │   └── models.py               # SQLAlchemy ORM models (User, Roadmap, Quiz, etc.)
│   ├── routers/                    # Modular API route controllers
│   │   ├── assessment_routes.py    # Diagnostic quiz generation & server-side grading
│   │   ├── auth_routes.py          # Signup, Login, Google OAuth, and SMTP OTP flows
│   │   ├── chat_routes.py          # Global AI chatbot advisory endpoints
│   │   ├── onboarding_routes.py    # Conversational profiling & goal confirmation
│   │   ├── roadmap_routes.py       # Core roadmap generation, node patching, adaptation
│   │   └── user_routes.py          # Profile, streak calculation, 90-day heatmap data
│   ├── services/                   # Business logic & external AI integrations
│   │   ├── groq_service.py         # AI Core: Prompts, JSON extraction, Groq inference
│   │   └── quiz_service.py         # Quiz evaluation and readiness calculation
│   ├── main.py                     # FastAPI entry point, CORS middleware, router assembly
│   └── requirements.txt            # Python production dependencies
│
├── frontend/                       # React 18 + Vite Single Page Application
│   ├── public/                     # Public static assets & icons
│   │   ├── favicon.svg             # Application favicon
│   │   ├── icons.svg               # SVG sprite definitions
│   │   └── waypoint.svg            # WayPoint official logo
│   ├── src/
│   │   ├── components/             # Reusable UI component library
│   │   │   ├── common/             # Domain widgets (Heatmap, Radar, ReadinessGauge, etc.)
│   │   │   ├── layout/             # TopNav, FloatingNav, and AISidebar
│   │   │   └── ui/                 # Accessible primitives (Buttons, Cards, Dialogs, etc.)
│   │   ├── context/
│   │   │   └── AppContext.jsx      # Global state (Multi-track persistence, auth hydration)
│   │   ├── data/
│   │   │   └── tracks.js           # Static track metadata & icon bindings
│   │   ├── hooks/                  # Custom hooks (useCountUp, useScrolled, useTypewriter)
│   │   ├── lib/
│   │   │   └── utils.js            # Tailwind merge & className utility
│   │   ├── pages/                  # Top-level view controllers
│   │   │   ├── AddSkill.jsx        # Skill addition modal view
│   │   │   ├── Auth.jsx            # Login, Signup, and OTP recovery interface
│   │   │   ├── Dashboard.jsx       # Analytics center (Radar, Heatmap, XP, Streak)
│   │   │   ├── FinalAssessment.jsx # Capstone certification quiz view
│   │   │   ├── Landing.jsx         # Marketing landing page & feature highlights
│   │   │   ├── Onboarding.jsx      # Conversational AI profiling flow
│   │   │   ├── PathSelect.jsx      # Career path explorer & selection screen
│   │   │   ├── Roadmap.jsx         # Interactive hierarchical learning tree
│   │   │   └── SkillCheck.jsx      # Pre-roadmap diagnostic quiz interface
│   │   ├── services/
│   │   │   └── api.js              # Centralized Axios API client with auth interceptors
│   │   ├── App.jsx                 # Route definitions & protected route guards
│   │   ├── index.css               # Tailwind directives & theme custom properties
│   │   └── main.jsx                # React DOM mounting entry point
│   ├── package.json                # Frontend package dependencies & scripts
│   ├── vercel.json                 # Edge SPA rewrite rules for direct routing
│   └── vite.config.js              # Vite bundler configuration & path aliases
│
├── docs/                           # Architectural briefs, PRDs, and criteria guides
│   ├── judging_criteria_merged.png# Evaluation matrix reference
│   ├── PRD-Requirements-Document-English.md
│   └── PROBLEM_STATEMENT.md
│
├── setup_and_run.bat               # Windows 1-Click Automated Setup & Launch Script
├── finalfinissummary.md            # Internal project context & troubleshooting guide
└── README.md                       # Complete architectural documentation
```

---

## ⚙️ Local Development Setup

### Prerequisites
* [Node.js](https://nodejs.org/) (v18.x or higher) & [npm](https://www.npmjs.com/)
* [Python](https://www.python.org/) (v3.11 or higher)
* [Git](https://git-scm.com/)
* Free Groq API Key ([Get one at console.groq.com](https://console.groq.com))
* Supabase PostgreSQL URL ([Create free project at supabase.com](https://supabase.com))

---

### 1. Clone the Repository
```bash
git clone https://github.com/ShanuPrajapati12005/WayPoint.git
cd WayPoint
```

---

### 2. Configure Environment Variables

Create `.env` files in both `backend/` and `frontend/` directories:

#### Backend Configuration (`backend/.env`):
```env
# Database (Supabase PostgreSQL Connection URL)
DATABASE_URL=postgresql+pg8000://postgres.[PROJECT_REF]:[PASSWORD]@aws-0-[REGION].pooler.supabase.com:6543/postgres

# Groq Cloud AI Engine
GROQ_API_KEY=gsk_your_groq_api_key_here
GROQ_MODEL=qwen/qwen3.8-27b

# Authentication Security
JWT_SECRET=your_super_secret_jwt_random_key_here_32_characters_minimum
FRONTEND_ORIGIN=http://localhost:5173

# Optional: Gmail SMTP for Password Reset OTP Emails
SMTP_EMAIL=your_email@gmail.com
SMTP_PASSWORD=your_gmail_app_password
```

#### Frontend Configuration (`frontend/.env`):
```env
# Backend API Base URL (Leave empty or set to localhost for development)
VITE_API_BASE_URL=http://localhost:8000
VITE_USE_MOCK=false
```

---

### 3. Launch Development Servers

#### Option A: 🪟 Windows 1-Click Automated Setup
Double-click the **`setup_and_run.bat`** file located in the project root. It automatically:
1. Creates a Python virtual environment (`.venv`)
2. Installs all backend dependencies (`pip install -r requirements.txt`)
3. Installs all frontend dependencies (`npm install`)
4. Spawns FastAPI on `http://localhost:8000`
5. Spawns Vite development server on `http://localhost:5173`

---

#### Option B: 🐧 Manual Multi-Terminal Setup (Linux / macOS / Windows)

```bash
# -----------------------------------------------
# Terminal 1: Backend Service (FastAPI)
# -----------------------------------------------
cd backend

# Create & activate virtual environment
python3 -m venv .venv
source .venv/bin/activate       # On Windows: .venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Start ASGI server
uvicorn main:app --reload --port 8000
```
* Backend live at: `http://localhost:8000`
* Interactive API Documentation (Swagger): `http://localhost:8000/docs`

```bash
# -----------------------------------------------
# Terminal 2: Frontend Client (React + Vite)
# -----------------------------------------------
cd frontend

# Install npm dependencies
npm install

# Start Vite dev server
npm run dev
```
* Frontend live at: `http://localhost:5173`

---

## 🌐 Production Deployment Architecture

* **Frontend**: Deployed on **Vercel** with automated continuous deployment from the `frontend/` directory. Direct routing and sub-path navigation are secured via `vercel.json` edge rewrites:
  ```json
  {
    "rewrites": [
      { "source": "/(.*)", "destination": "/index.html" }
    ]
  }
  ```
* **Backend**: Containerized web service hosted on **Render** running Python 3.11 with `uvicorn main:app --host 0.0.0.0 --port $PORT`.
* **Database**: **Supabase** Managed PostgreSQL running on AWS infrastructure with high-availability connection pooling.
* **Keep-Alive Daemon**: Scheduled cron ping configured at **`cron-job.org`** targeting `https://waypoint-backend-4360.onrender.com/api/health` every 10 minutes to guarantee zero cold-start dormancy.

---

## 👨‍💻 Author & Contributions

Built with dedication and architectural precision by **Shanu Prajapati**.

* **GitHub**: [@ShanuPrajapati12005](https://github.com/ShanuPrajapati12005)
* **Project Repository**: [https://github.com/ShanuPrajapati12005/WayPoint](https://github.com/ShanuPrajapati12005/WayPoint)
* **Live Deployment**: [https://waypointwp.vercel.app/](https://waypointwp.vercel.app/)

Contributions, issue reports, and feature proposals are welcome! Feel free to visit the [Issues Tracker](https://github.com/ShanuPrajapati12005/WayPoint/issues).

---

<div align="center">
  <sub>WayPoint — Career Readiness & Adaptive AI Learning Path Recommender • MIT License</sub>
</div>

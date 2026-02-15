# Design - InfluMatch

## Overview

This document describes the technical architecture and design decisions for **InfluMatch**, an AI-powered influencer-brand matching platform built for the **AWS AI for Bharat Hackathon 2026**. The system leverages a modern full-stack architecture with a Python FastAPI backend, Next.js frontend, and AI integrations via **Amazon Bedrock** / OpenRouter and Apify. The project was developed using **Kiro** (AWS's spec-driven AI IDE) for requirements and design generation.

---

## Architecture

```mermaid
graph TB
    subgraph Dev["Development (AWS Kiro)"]
        K[Kiro IDE<br/>Spec-Driven Development]
    end

    subgraph Frontend["Frontend (Next.js 14)"]
        LP[Landing Page]
        Auth[Login / Signup]
        BD[Brand Dashboard]
        ID[Influencer Dashboard]
        OB[Onboarding Flow]
    end

    subgraph Hosting["AWS Hosting"]
        AMP[AWS Amplify / Vercel]
        ECS[AWS ECS / Railway]
    end

    subgraph Backend["Backend (FastAPI)"]
        AR[Auth Router]
        BR[Brands Router]
        CR[Campaigns Router]
        IR[Influencers Router]
        MR[Matching Router]
        AIR[AI Router]
        OR[Onboarding Router]
    end

    subgraph Services["Service Layer"]
        AIS[AI Service]
        MS[Matching Service]
        ES[Embedding Service]
        SS[Scraper Service]
    end

    subgraph AWS_AI["AWS AI Layer"]
        BR_AI[Amazon Bedrock<br/>Claude / Titan Models]
        ORA[OpenRouter API<br/>Multi-Model Gateway]
    end

    subgraph External["External Services"]
        APF[Apify Instagram Scraper]
    end

    subgraph Data["AWS Data Layer"]
        RDS[(Amazon RDS / Supabase<br/>PostgreSQL)]
    end

    K -->|generates| Frontend
    K -->|generates| Backend
    AMP -->|hosts| Frontend
    ECS -->|hosts| Backend
    Frontend -->|HTTP/REST| Backend
    Backend --> Services
    AIS -->|LLM Calls| BR_AI
    AIS -.->|Fallback| ORA
    SS -->|Profile Scrape| APF
    ES -->|sentence-transformers| RDS
    Services --> RDS
```

---

## Tech Stack

| Layer                 | Technology                                      | Rationale                                                         |
| --------------------- | ----------------------------------------------- | ----------------------------------------------------------------- |
| **IDE / Dev Tooling** | **AWS Kiro**                                    | Spec-driven development — generated requirements.md and design.md |
| **Frontend**          | Next.js 14 (App Router)                         | SSR, file-based routing, optimized builds                         |
| **Frontend Hosting**  | **AWS Amplify** / Vercel                        | Managed hosting with CI/CD, edge CDN                              |
| **UI Components**     | Radix UI + Tailwind CSS                         | Accessible components + utility-first styling                     |
| **State Management**  | Zustand                                         | Lightweight, minimal boilerplate                                  |
| **HTTP Client**       | Axios                                           | Interceptors for auth token injection                             |
| **Backend**           | FastAPI (Python)                                | Async support, automatic OpenAPI docs, great for AI workloads     |
| **Backend Hosting**   | **AWS ECS** / Railway                           | Container-based deployment with auto-scaling                      |
| **ORM**               | SQLAlchemy 2.0 (async)                          | Modern async queries, mature ecosystem                            |
| **Database**          | SQLite (dev) / **Amazon RDS** PostgreSQL (prod) | Zero-setup dev, AWS-managed prod                                  |
| **Auth**              | JWT (python-jose) + bcrypt                      | Stateless auth, secure password hashing                           |
| **AI/LLM**            | **Amazon Bedrock** (Claude) + OpenRouter        | AWS-native AI with multi-model fallback                           |
| **Embeddings**        | sentence-transformers (local)                   | Pre-loaded at startup, no external API cost                       |
| **Scraping**          | Apify                                           | Managed Instagram scraper with structured output                  |
| **Compression**       | GZip Middleware                                 | 60-80% response size reduction                                    |

---

## Data Models

### Entity Relationship Diagram

```mermaid
erDiagram
    USER ||--o| BRAND : "has (if role=brand)"
    USER ||--o| INFLUENCER : "has (if role=influencer)"
    BRAND ||--o{ CAMPAIGN : creates
    CAMPAIGN ||--o{ MATCH : generates
    INFLUENCER ||--o{ MATCH : "matched to"

    USER {
        uuid id PK
        string email UK
        string password_hash
        string role "brand | influencer"
        boolean is_active
        timestamp created_at
    }

    BRAND {
        uuid id PK
        uuid user_id FK
        string company_name
        string industry
        text description
        string location
        string website
        jsonb context_json "AI-extracted"
    }

    INFLUENCER {
        uuid id PK
        uuid user_id FK
        string instagram_handle UK
        string full_name
        text bio
        int followers_count
        float engagement_rate
        string location
        text[] niches
        jsonb context_json "AI-extracted"
        jsonb raw_instagram_data
        float rate_per_post
        float rate_per_reel
    }

    CAMPAIGN {
        uuid id PK
        uuid brand_id FK
        string title
        text description
        text requirements
        float budget_min
        float budget_max
        string target_location
        text[] target_niches
        string content_type
        string status "draft|active|paused|completed"
        jsonb context_json "AI-extracted"
    }

    MATCH {
        uuid id PK
        uuid campaign_id FK
        uuid influencer_id FK
        float match_score "0-100"
        jsonb match_breakdown
        string status "recommended|pitched|accepted|rejected"
        text pitch_text
        string pitched_by "brand | influencer"
    }
```

### AI-Extracted Context Schemas

**Influencer `context_json`:**

```json
{
  "primary_niche": "Food & Dining",
  "secondary_niches": ["Travel", "Lifestyle"],
  "location": { "city": "Ranchi", "state": "Jharkhand", "country": "India" },
  "content_style": {
    "tone": "casual",
    "format_preference": ["reels"],
    "posting_frequency": "daily"
  },
  "audience_insights": {
    "primary_age_group": "18-34",
    "gender_split": { "male": 45, "female": 55 },
    "location_concentration": "Ranchi (70%)",
    "interests": ["local food", "cafes", "street food"]
  },
  "brand_suitability": {
    "ideal_brands": ["local restaurants", "cafes"],
    "estimated_rate": "₹5,000-₹15,000 per reel"
  }
}
```

**Campaign `context_json`:**

```json
{
  "campaign_type": "product_launch",
  "brand_context": {
    "industry": "Food & Beverage",
    "brand_stage": "local_business",
    "target_market": "Ranchi"
  },
  "ideal_influencer": {
    "niches": ["food"],
    "follower_range": "10K-50K",
    "location_requirement": "Ranchi"
  },
  "campaign_goals": ["awareness", "foot_traffic"],
  "key_messages": ["new menu launch", "local ingredients"]
}
```

---

## API Design

### Route Structure

All endpoints are prefixed with `/api/v1`.

| Module          | Endpoints                                                                                                                                                  | Auth                                    |
| --------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------- |
| **Auth**        | `POST /auth/register`, `POST /auth/login`, `GET /auth/me`                                                                                                  | Public (register/login), Protected (me) |
| **Brands**      | `POST /brands/profile`, `GET /brands/profile`, `PUT /brands/profile`                                                                                       | Brand only                              |
| **Campaigns**   | `POST /campaigns`, `GET /campaigns`, `GET /campaigns/{id}`, `PUT /campaigns/{id}`, `GET /campaigns/discover`                                               | Brand (create/edit), Any auth (read)    |
| **Influencers** | `POST /influencers/profile`, `GET /influencers/profile`, `PUT /influencers/profile/{id}`, `POST /influencers/scrape/{handle}`, `GET /influencers/discover` | Influencer (profile), Brand (discover)  |
| **Matching**    | `POST /matching/campaign/{id}`, `GET /matching/campaign/{id}`, `GET /matching/my-matches`, `PUT /matching/{id}/status`                                     | Protected                               |
| **AI**          | `POST /ai/extract-context`, `POST /ai/generate-pitch`                                                                                                      | Protected                               |
| **Onboarding**  | `POST /onboarding/brand`, `POST /onboarding/influencer`, `POST /onboarding/v2/*`                                                                           | Protected                               |

### Authentication Flow

```mermaid
sequenceDiagram
    participant U as User
    participant F as Frontend
    participant B as Backend
    participant DB as Database

    U->>F: Submit registration form
    F->>B: POST /auth/register {email, password, role}
    B->>B: Hash password (bcrypt)
    B->>DB: Insert user record
    B->>B: Generate JWT token
    B-->>F: {access_token, user}
    F->>F: Store token (localStorage)
    F-->>U: Redirect to onboarding
```

---

## Matching Algorithm

### Weighted Multi-Factor Scoring

The core matching engine uses a deterministic weighted scoring approach for explainability:

```mermaid
graph LR
    subgraph Inputs
        CC[Campaign Context JSON]
        IC[Influencer Context JSON]
    end

    subgraph Scoring["Dimension Scoring"]
        LS[Location Score<br/>Weight: 30%]
        NS[Niche Score<br/>Weight: 25%]
        AS[Audience Score<br/>Weight: 20%]
        BS[Budget Score<br/>Weight: 15%]
        ES[Engagement Score<br/>Weight: 10%]
    end

    subgraph Output
        FS[Final Score 0-100]
        BD[Breakdown + Reasons]
    end

    CC --> LS & NS & AS & BS & ES
    IC --> LS & NS & AS & BS & ES
    LS & NS & AS & BS & ES --> FS
    LS & NS & AS & BS & ES --> BD
```

| Dimension      | Weight | Method                                                   | Scoring                                                     |
| -------------- | ------ | -------------------------------------------------------- | ----------------------------------------------------------- |
| **Location**   | 30%    | String match of campaign target vs influencer city/state | Exact city: 100, same state: 70, same region: 50, other: 20 |
| **Niche**      | 25%    | Jaccard similarity of niche sets                         | `intersection / union × 100`                                |
| **Audience**   | 20%    | Age range overlap + location concentration               | Up to 50 per sub-factor                                     |
| **Budget**     | 15%    | Estimated rate vs campaign budget range                  | Within: 100, below: 80, slightly above: 60, far: 30         |
| **Engagement** | 10%    | Actual rate vs expected rate for follower tier           | `min(actual/expected × 100, 100)`                           |

### Hybrid Enhancement (Embeddings)

For semantic matching beyond structured fields, the system can optionally use:

1.  **Embedding generation** — `sentence-transformers` model (pre-loaded at startup) converts influencer/campaign text summaries into 384-dimensional vectors
2.  **Cosine similarity** — Candidates retrieved by vector proximity
3.  **Re-ranking** — Top-50 embedding candidates re-ranked using weighted scoring (60% weighted + 40% embedding)

---

## Component Design

### Backend Components

#### `services/ai_service.py`

- Wraps OpenRouter API calls for all LLM operations
- Prompt templates for: influencer context extraction, campaign context extraction, pitch generation, campaign assistant
- Structured JSON output parsing with fallback handling
- Model selection: Claude 3 Haiku (fast extraction), Claude 3 Sonnet (complex reasoning)

#### `services/matching_service.py`

- Implements all five scoring dimensions
- `calculate_match_score()` — orchestrates dimension scoring and weighted aggregation
- Returns `MatchResult` with total score, per-dimension breakdown, and human-readable reasons
- Supports batch scoring of all influencers against a campaign

#### `services/embedding_service.py`

- Loads `sentence-transformers` model at startup (pre-loaded via background thread to avoid cold-start)
- Generates embeddings for influencer and campaign text representations
- Provides cosine similarity search for hybrid matching

#### `services/scraper_service.py`

- Wraps Apify Instagram Profile Scraper API
- Extracts: username, bio, follower/following counts, posts, hashtags, engagement metrics, business category
- Error handling for private accounts, rate limits, and API failures

### Frontend Components

#### `app/dashboard/brand/`

- Campaign list with status indicators and match counts
- Campaign creation form with AI-assisted mode
- Influencer recommendation cards with match scores and breakdowns
- Pitch generation modal with tone selection

#### `app/dashboard/influencer/`

- Profile display with AI-extracted context visualization
- Campaign discovery feed ranked by match score
- Campaign detail view with match breakdown
- Pitch generation interface

#### `components/onboarding/`

- Multi-step brand onboarding (company details, industry, location)
- Multi-step influencer onboarding (Instagram handle input, profile import, context review)
- Progress indicators and validation

#### `components/ui/`

- Shared component library built on Radix UI primitives
- Match score badges, breakdown tooltips, skeleton loaders
- Toast notification system, modals, form inputs

---

## Infrastructure & Deployment

```mermaid
graph LR
    subgraph AWS_Cloud["AWS Cloud"]
        AMP[AWS Amplify] -->|hosts| FE[Next.js Frontend]
        ECS[AWS ECS / Fargate] -->|hosts| BE[FastAPI Backend]
        RDS[(Amazon RDS<br/>PostgreSQL)]
        BRK[Amazon Bedrock]
    end

    FE -->|API calls| BE
    BE -->|queries| RDS
    BE -->|LLM calls| BRK
    BE -.->|fallback| OR[OpenRouter]
    BE -->|scrape| AP[Apify]
```

| Component | Dev              | Production (AWS)            |
| --------- | ---------------- | --------------------------- |
| IDE       | **AWS Kiro**     | **AWS Kiro**                |
| Frontend  | `localhost:3000` | **AWS Amplify**             |
| Backend   | `localhost:8000` | **AWS ECS / Fargate**       |
| Database  | SQLite file      | **Amazon RDS** PostgreSQL   |
| AI/LLM    | OpenRouter API   | **Amazon Bedrock** (Claude) |
| Scraping  | Apify API        | Apify API                   |

---

## Security Considerations

- **Authentication**: Stateless JWT tokens with expiration
- **Authorization**: Role-based middleware — brand-only and influencer-only endpoint guards
- **CORS**: Restricted to frontend origin only
- **API Keys**: Stored in environment variables, never committed to source
- **Input Validation**: Pydantic schema validation on all request bodies

---

## Performance Optimizations

- **GZip Middleware**: Compresses responses > 1KB (60-80% payload reduction)
- **Embedding Pre-loading**: Model loaded via background thread at startup (eliminates 5-10s cold start)
- **Async I/O**: All database queries and external API calls use async/await
- **Batch Matching**: Score all influencers in a single pass rather than per-request
- **Context Caching**: AI-extracted context stored on records, not re-computed unless explicitly refreshed

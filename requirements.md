# Requirements - InfluMatch

## Overview

**InfluMatch** is an AI-powered two-sided marketplace that connects local brands (tier-2/tier-3 Indian cities) with hyper-local micro-influencers. The platform uses AI to analyze influencer profiles, understand campaign requirements, score matches, and generate personalized outreach pitches — solving the discovery gap in India's creator economy.

**Hackathon:** AWS AI for Bharat Hackathon 2026  
**Theme:** AI for Media, Content & Digital Experiences  
**Built with:** AWS Kiro (Spec-Driven Development) | Amazon Bedrock | AWS Amplify | Amazon RDS

---

## User Stories

### Story 1: Brand Registration & Onboarding

**As a** local brand owner,  
**I want to** register on the platform and set up my business profile,  
**so that** I can start discovering relevant influencers for my campaigns.

#### Acceptance Criteria

- WHEN a brand owner visits the signup page, THE SYSTEM SHALL display a registration form requesting email, password, and role selection (brand/influencer).
- WHEN a brand owner submits valid registration details with role "brand", THE SYSTEM SHALL create a user account, generate a JWT token, and redirect to the brand onboarding flow.
- WHEN a registered brand user completes onboarding, THE SYSTEM SHALL store the brand profile including company name, industry, description, location, website, and contact details.
- WHEN a brand profile is saved, THE SYSTEM SHALL use AI (via OpenRouter LLM) to extract structured context (industry classification, target market, brand stage) and store it as `context_json`.
- WHEN a brand owner logs in with valid credentials, THE SYSTEM SHALL return a JWT access token and the user's role to enable role-based routing.

---

### Story 2: Influencer Registration & Instagram Import

**As an** influencer,  
**I want to** register and import my Instagram profile automatically,  
**so that** my niche, audience, and engagement data are captured without manual entry.

#### Acceptance Criteria

- WHEN an influencer registers and provides their Instagram handle, THE SYSTEM SHALL call the Apify Instagram Profile Scraper to fetch profile data (bio, follower count, posts, hashtags, engagement metrics, business category).
- WHEN the Instagram scrape completes successfully, THE SYSTEM SHALL run AI context extraction to determine: primary niche, secondary niches, location (city/state/country), content style, audience insights (age group, gender split, location concentration, interests), and brand suitability.
- WHEN the AI extraction finishes, THE SYSTEM SHALL store the raw scraped data in `raw_instagram_data` and the structured context in `context_json` on the influencer record.
- WHEN an influencer requests a profile refresh, THE SYSTEM SHALL re-scrape the Instagram profile and re-run AI context extraction, updating stored data with fresh results.
- WHEN the Apify scrape fails (e.g., private account, rate limit), THE SYSTEM SHALL return a graceful error message and allow the influencer to enter profile details manually.

---

### Story 3: Campaign Creation

**As a** brand,  
**I want to** create a marketing campaign with my requirements,  
**so that** the platform can match me with suitable influencers.

#### Acceptance Criteria

- WHEN a brand creates a campaign, THE SYSTEM SHALL accept: title, description, requirements, budget range (min/max), target location, target niches, target follower range, content type preference (reel/post/story/any), deliverables, and start/end dates.
- WHEN a campaign is submitted, THE SYSTEM SHALL run AI campaign context extraction to produce structured data: campaign type, brand context, ideal influencer profile, campaign goals, key messages, and red flags — stored as `context_json`.
- WHEN a campaign is created successfully, THE SYSTEM SHALL set its status to "active" and make it discoverable to influencers.
- WHEN a brand views their dashboard, THE SYSTEM SHALL display all their campaigns with status indicators (draft, active, paused, completed) and match counts.
- WHEN a brand uses the AI Campaign Assistant, THE SYSTEM SHALL guide them through campaign creation via a conversational chat interface that collects requirements incrementally and auto-creates the campaign upon completion.

---

### Story 4: AI-Powered Influencer-Campaign Matching

**As a** brand with an active campaign,  
**I want to** see AI-ranked influencer recommendations with explainable match scores,  
**so that** I can identify the best-fit creators for my campaign.

#### Acceptance Criteria

- WHEN a brand requests matches for a campaign, THE SYSTEM SHALL score every eligible influencer using a weighted multi-factor algorithm: Location Match (30%), Niche Alignment (25%), Audience Fit (20%), Budget Compatibility (15%), Engagement Quality (10%).
- WHEN calculating location scores, THE SYSTEM SHALL assign: 100 for exact city match, 70 for same state, 50 for same region, and 20 for different region.
- WHEN calculating niche scores, THE SYSTEM SHALL use Jaccard similarity between the campaign's target niches and the influencer's detected niches.
- WHEN calculating audience scores, THE SYSTEM SHALL evaluate age range overlap and audience geographic concentration relative to the campaign's target location.
- WHEN calculating budget scores, THE SYSTEM SHALL compare the influencer's estimated rate against the campaign budget range (100 if within range, 80 if below, 60 if slightly above, 30 if significantly above).
- WHEN calculating engagement scores, THE SYSTEM SHALL benchmark the influencer's engagement rate against expected rates for their follower tier (nano 8%, micro 5%, mid 3%, macro 1.5%).
- WHEN match results are returned, THE SYSTEM SHALL include a detailed breakdown for each match showing individual dimension scores and human-readable reasons, enabling brands to understand _why_ each influencer was recommended.
- WHEN the platform has embeddings enabled, THE SYSTEM SHALL use a hybrid approach — retrieving top-50 candidates via cosine similarity on sentence-transformer embeddings, then re-ranking with the weighted scoring algorithm (60% weighted + 40% embedding).

---

### Story 5: Influencer Campaign Discovery

**As an** influencer,  
**I want to** discover campaigns that match my niche and location,  
**so that** I can find relevant brand collaboration opportunities.

#### Acceptance Criteria

- WHEN an influencer views their dashboard, THE SYSTEM SHALL display campaigns ranked by match score relative to the influencer's profile context.
- WHEN an influencer browses campaigns, THE SYSTEM SHALL provide filters for niche, location, budget range, and follower requirements.
- WHEN an influencer views a campaign, THE SYSTEM SHALL show the campaign details, brand profile, match score, and a breakdown explaining the match.
- WHEN an influencer is interested in a campaign, THE SYSTEM SHALL allow them to generate an AI pitch and submit it to the brand.

---

### Story 6: AI Pitch Generation

**As a** brand or influencer,  
**I want to** generate a personalized AI outreach message,  
**so that** I can reach out effectively to a matched counterpart.

#### Acceptance Criteria

- WHEN a brand requests a pitch to an influencer, THE SYSTEM SHALL generate a personalized message that references the influencer's specific content, explains the brand, describes the collaboration, highlights match reasons, and includes clear next steps — all under 150 words.
- WHEN an influencer requests a pitch to a brand, THE SYSTEM SHALL generate a message showing genuine campaign interest, highlighting relevant experience and audience, explaining unique suitability, proposing content ideas, and including availability — under 150 words.
- WHEN generating a pitch, THE SYSTEM SHALL accept a tone parameter (professional, casual, friendly) and adapt the language accordingly.
- WHEN a pitch is generated, THE SYSTEM SHALL inject real context from both the match breakdown and the extracted profiles (not generic templates).
- WHEN a pitch is sent, THE SYSTEM SHALL store it on the match record with the pitched_by indicator and timestamp.

---

### Story 7: Match Management & Outreach Flow

**As a** brand or influencer,  
**I want to** manage my matches — pitch, accept, or reject,  
**so that** I can move conversations forward efficiently.

#### Acceptance Criteria

- WHEN a match is created by the system, THE SYSTEM SHALL set its status to "recommended".
- WHEN either party sends a pitch on a match, THE SYSTEM SHALL update the match status to "pitched" with the pitch text and timestamp.
- WHEN the receiving party responds, THE SYSTEM SHALL update the match status to "accepted" or "rejected" with an optional response text.
- WHEN a user views their matches, THE SYSTEM SHALL display them grouped by status with the match score and counterpart profile summary.

---

### Story 8: Influencer Discovery & Filtering

**As a** brand,  
**I want to** browse and filter the influencer directory,  
**so that** I can manually discover creators outside of campaign-specific matches.

#### Acceptance Criteria

- WHEN a brand accesses the influencer discovery page, THE SYSTEM SHALL display influencer cards with profile picture, handle, follower count, location, niches, and engagement rate.
- WHEN a brand applies filters (niche, location, follower range), THE SYSTEM SHALL return only influencers matching the criteria.
- WHEN a brand clicks on an influencer card, THE SYSTEM SHALL display the full profile including AI-extracted context, audience insights, content style, and brand suitability analysis.

---

### Story 9: Authentication & Role-Based Access

**As a** platform user,  
**I want** secure authentication with role-based access control,  
**so that** brands and influencers see only their relevant features.

#### Acceptance Criteria

- WHEN a user registers, THE SYSTEM SHALL hash their password using bcrypt and store it securely.
- WHEN a user logs in, THE SYSTEM SHALL validate credentials and issue a JWT access token with the user's ID and role.
- WHEN an unauthenticated request accesses a protected endpoint, THE SYSTEM SHALL return a 401 Unauthorized error.
- WHEN a brand user accesses an influencer-only endpoint (or vice versa), THE SYSTEM SHALL return a 403 Forbidden error.
- WHEN a JWT token expires, THE SYSTEM SHALL return a 401 error prompting re-authentication.

---

### Story 10: Platform Responsiveness & UX

**As a** user on any device,  
**I want** a responsive, modern interface with smooth interactions,  
**so that** I have a premium experience on both desktop and mobile.

#### Acceptance Criteria

- WHEN the platform is accessed on mobile, THE SYSTEM SHALL render responsive layouts that adapt to screen sizes using Tailwind CSS breakpoints.
- WHEN data is loading, THE SYSTEM SHALL display skeleton loaders and appropriate loading states.
- WHEN an API error occurs, THE SYSTEM SHALL show user-friendly error messages with retry options.
- WHEN a user completes a key action (pitch sent, campaign created), THE SYSTEM SHALL show a toast notification confirming success.

---

## Non-Functional Requirements

| Requirement             | Target                                               |
| ----------------------- | ---------------------------------------------------- |
| API Response Time       | < 500ms for standard CRUD, < 5s for AI operations    |
| AI Context Extraction   | Complete within 10 seconds per profile               |
| Matching Computation    | Score 100+ influencers in < 3 seconds                |
| Concurrent Users        | Support 50+ simultaneous users                       |
| Data Security           | Passwords hashed (bcrypt), JWT auth, CORS restricted |
| Embedding Model Loading | Pre-loaded at startup to avoid cold-start latency    |
| Response Compression    | GZip for payloads > 1KB (60-80% size reduction)      |

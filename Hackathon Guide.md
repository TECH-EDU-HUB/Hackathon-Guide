# 🚀 Hackathon Developer Arsenal

> A practical, categorized reference for building, integrating, testing, deploying and presenting projects during hackathons.

**Goal:** Find the right tool/API in seconds instead of wasting hackathon time searching the internet.

---

# 📑 Table of Contents

1. [🔥 Quick Decision Guide](#-quick-decision-guide)
2. [🤖 AI & LLM APIs](#-ai--llm-apis)
3. [🧠 AI Model Platforms](#-ai-model-platforms)
4. [👁️ Computer Vision](#️-computer-vision)
5. [🎙️ Speech & Audio AI](#-speech--audio-ai)
6. [🎨 Image & Video Generation](#-image--video-generation)
7. [🔎 Search & Web Intelligence](#-search--web-intelligence)
8. [🗄️ Databases](#️-databases)
9. [🔐 Authentication](#-authentication)
10. [☁️ Backend-as-a-Service](#️-backend-as-a-service)
11. [🌐 APIs & API Testing](#-apis--api-testing)
12. [💳 Payments](#-payments)
13. [📍 Maps & Location](#-maps--location)
14. [📱 SMS, WhatsApp & Communication](#-sms-whatsapp--communication)
15. [📧 Email](#-email)
16. [📦 File & Object Storage](#-file--object-storage)
17. [⚡ Realtime](#-realtime)
18. [🚀 Deployment](#-deployment)
19. [🐳 Containers](#-containers)
20. [🔧 Developer Tools](#-developer-tools)
21. [🎨 UI / UX / Design](#-ui--ux--design)
22. [🧪 Testing](#-testing)
23. [📊 Analytics & Monitoring](#-analytics--monitoring)
24. [🔄 Automation & Workflows](#-automation--workflows)
25. [🧑‍💻 AI Coding Tools](#-ai-coding-tools)
26. [🧩 MCP & AI Agents](#-mcp--ai-agents)
27. [📚 Free APIs](#-free-apis)
28. [📦 Open-Source Resources](#-open-source-resources)
29. [🛡️ Security](#️-security)
30. [🏆 Hackathon Workflow](#-hackathon-workflow)
31. [⚠️ Rules for API Keys](#️-rules-for-api-keys)
32. [🔥 Recommended Hackathon Stack](#-recommended-hackathon-stack)

---

# 🔥 Quick Decision Guide

Don't choose tools randomly.

| Requirement                  | First Choice         | Alternatives                     |
| ---------------------------- | -------------------- | -------------------------------- |
| LLM chatbot                  | Gemini / OpenAI      | Claude / Groq / OpenRouter       |
| Cheapest LLM experimentation | Gemini / Groq        | OpenRouter / Hugging Face        |
| Multiple AI models           | OpenRouter           | Hugging Face                     |
| Run open-source AI models    | Hugging Face         | Replicate                        |
| Image generation             | Replicate            | Hugging Face                     |
| Text-to-speech               | ElevenLabs           | Google / OpenAI                  |
| Speech-to-text               | Gemini / OpenAI      | AssemblyAI                       |
| Database                     | Supabase             | Firebase / Neon                  |
| Authentication               | Supabase Auth        | Firebase Auth / Clerk            |
| File storage                 | Supabase Storage     | Firebase Storage / Cloudflare R2 |
| Realtime app                 | Supabase Realtime    | Firebase                         |
| Payments in India            | Razorpay             | Stripe                           |
| Maps                         | Google Maps          | Mapbox / OpenStreetMap           |
| Email                        | Resend               | SendGrid                         |
| SMS/WhatsApp                 | Twilio               | WhatsApp Cloud API               |
| API testing                  | Postman              | Insomnia / Bruno                 |
| Frontend deployment          | Vercel               | Netlify / Cloudflare             |
| Backend/serverless           | Vercel / Cloudflare  | Render / Railway                 |
| Containers                   | Docker               | Podman                           |
| UI design                    | Figma                | Canva                            |
| Error monitoring             | Sentry               | LogRocket                        |
| Product analytics            | PostHog              | Firebase Analytics               |
| Git hosting                  | GitHub               | GitLab                           |
| CI/CD                        | GitHub Actions       | GitLab CI                        |
| AI coding                    | Cursor / Claude Code | GitHub Copilot / Windsurf        |
| AI model playground          | Hugging Face         | OpenRouter                       |

---

# 🤖 AI & LLM APIs

## 1. OpenAI

**Use for:**

* Chatbots
* Reasoning
* Structured output
* Function/tool calling
* Vision
* Audio
* Embeddings
* AI agents

**Website:** https://platform.openai.com/

**Best when:** You need a polished general-purpose AI API.

---

## 2. Google Gemini

**Use for:**

* Chat
* Multimodal AI
* Image understanding
* Long-context applications
* Agentic applications
* Structured responses

**API:** Gemini API

**Docs:** https://ai.google.dev/

Gemini currently provides standard content generation as well as streaming and real-time APIs, with Google's newer Interactions API positioned for agentic workflows.

**Best when:** You need strong multimodal capabilities and want to prototype quickly.

---

## 3. Anthropic Claude

**Use for:**

* Reasoning
* Long documents
* Coding
* Agents
* Structured analysis

**Docs:** https://docs.anthropic.com/

**Best when:** The project requires serious reasoning or document analysis.

---

## 4. Groq

**Use for:**

* Extremely fast inference
* Chatbots
* Voice applications
* AI agents
* Rapid prototypes

**Docs:** https://console.groq.com/docs

Groq exposes OpenAI-compatible chat-completion endpoints plus audio transcription, translation, speech and model APIs.

**Best when:** Response speed matters.

---

## 5. OpenRouter

**Use for:**

* Accessing multiple LLM providers
* Switching models
* Comparing models
* Fallback models

**Website:** https://openrouter.ai/

**Best when:** You don't want your application locked to one AI provider.

---

# 🧠 AI MODEL PLATFORMS

## Hugging Face

**Use for:**

* Open-source models
* Datasets
* NLP
* Computer vision
* Embeddings
* Model inference
* Spaces
* Fine-tuning

**Website:** https://huggingface.co/

Hugging Face currently provides Hub model/dataset hosting, client libraries, Spaces and inference providers.

### Useful resources

* Models
* Datasets
* Spaces
* Transformers
* Inference Providers
* Embeddings

**Best when:** You need an open-source ML model.

---

## Replicate

**Use for:**

* Running AI models through APIs
* Image generation
* Video generation
* Audio
* Computer vision
* Custom models

**Docs:** https://replicate.com/docs

Replicate lets you run published models through a cloud API and also supports custom models, fine-tuning and webhooks.

**Best when:** You found an interesting model but don't want to manage GPU infrastructure.

---

# 👁️ COMPUTER VISION

## General

| Tool          | Use                       |
| ------------- | ------------------------- |
| OpenCV        | Image/video processing    |
| YOLO          | Object detection          |
| Ultralytics   | YOLO ecosystem            |
| MediaPipe     | Vision + pose             |
| OpenAI Vision | Image understanding       |
| Gemini Vision | Image/video understanding |
| Hugging Face  | Vision models             |
| Roboflow      | Dataset + CV workflow     |
| CVAT          | Image annotation          |
| Label Studio  | Data labeling             |
| SAM           | Image segmentation        |

### Common hackathon problems

**Object detection**
→ YOLO

**Segmentation**
→ SAM / YOLO / Hugging Face

**Face/pose tracking**
→ MediaPipe

**Image preprocessing**
→ OpenCV

**Dataset annotation**
→ CVAT / Label Studio

---

# 🎙️ SPEECH & AUDIO AI

## Speech-to-Text

| Tool       | Use                 |
| ---------- | ------------------- |
| OpenAI     | Transcription       |
| Gemini     | Audio understanding |
| AssemblyAI | Speech AI           |
| Deepgram   | Speech recognition  |
| Whisper    | Open-source STT     |

## Text-to-Speech

| Tool         | Use                 |
| ------------ | ------------------- |
| ElevenLabs   | High-quality voices |
| OpenAI       | TTS                 |
| Google Cloud | TTS                 |
| Azure        | TTS                 |

ElevenLabs provides HTTP/WebSocket APIs and official Python and JavaScript libraries.

---

# 🎨 IMAGE & VIDEO GENERATION

## Image

* OpenAI image generation
* Gemini image capabilities
* Stable Diffusion
* FLUX
* Replicate
* Hugging Face

## Video

* Runway
* Kling
* Luma
* Replicate
* Google video models

**Hackathon warning:** Don't build your entire project around an expensive video API unless video generation is actually the core innovation.

---

# 🔎 SEARCH & WEB INTELLIGENCE

| Tool                   | Purpose               |
| ---------------------- | --------------------- |
| Tavily                 | AI web search         |
| Serper                 | Google search API     |
| Brave Search API       | Search                |
| Bing Search APIs       | Search                |
| Exa                    | AI-oriented search    |
| Firecrawl              | Web scraping/crawling |
| Jina Reader            | Web → clean text      |
| Wikipedia API          | Knowledge             |
| Google Knowledge Graph | Entity information    |

### Typical architecture

```text
User
 ↓
AI Agent
 ↓
Search API
 ↓
Web pages
 ↓
Extraction
 ↓
LLM
 ↓
Answer
```

---

# 🗄️ DATABASES

## Supabase

**Use for:**

* PostgreSQL
* Authentication
* Storage
* Realtime
* Edge Functions
* REST APIs
* Vector/search features

Supabase automatically exposes a REST API from your database schema and provides Postgres, Auth, Storage, Realtime and Edge Functions in one platform.

**Website:** https://supabase.com/

### Hackathon rating

**★★★★★**

One of the best default choices.

---

## Firebase

**Use for:**

* Authentication
* Firestore
* Realtime Database
* Storage
* Cloud Functions
* Notifications
* Mobile applications

Firebase provides SDKs, REST APIs, Admin SDKs, FCM and platform-specific APIs.

**Website:** https://firebase.google.com/

---

## Other databases

| Database    | Best use                 |
| ----------- | ------------------------ |
| PostgreSQL  | General applications     |
| MySQL       | General applications     |
| MongoDB     | Document data            |
| Redis       | Cache / realtime         |
| Neon        | Serverless PostgreSQL    |
| PlanetScale | MySQL                    |
| SQLite      | Small/local applications |
| DuckDB      | Analytics                |
| Pinecone    | Vector database          |
| Qdrant      | Vector search            |
| Weaviate    | Vector search            |
| Chroma      | Local/vector AI apps     |

---

# 🔐 AUTHENTICATION

| Tool          | Features                   |
| ------------- | -------------------------- |
| Supabase Auth | Email/OAuth/passwordless   |
| Firebase Auth | Google/social/email        |
| Clerk         | Modern authentication      |
| Auth0         | Enterprise authentication  |
| Better Auth   | Application authentication |
| Auth.js       | JavaScript authentication  |

### Fastest choices

**Supabase project → Supabase Auth**

**Firebase project → Firebase Auth**

**Modern Next.js application → Clerk/Auth.js**

---

# ☁️ BACKEND-AS-A-SERVICE

## Supabase

```text
Database
+
Auth
+
Storage
+
Realtime
+
API
+
Functions
```

## Firebase

```text
Auth
+
Firestore
+
Storage
+
Functions
+
Notifications
```

## Appwrite

```text
Auth
+
Database
+
Storage
+
Functions
+
Messaging
```

---

# 🌐 APIs & API TESTING

## Postman

Use it to:

* Send API requests
* Test endpoints
* Store environments
* Manage API collections
* Test authentication
* Create automated tests
* Debug APIs

Postman supports HTTP, GraphQL, gRPC, WebSocket, MQTT, AI models and MCP servers.

**Website:** https://www.postman.com/

### Other tools

* Bruno
* Insomnia
* Hoppscotch
* curl
* HTTPie

---

# 💳 PAYMENTS

## Razorpay

**Best for Indian hackathons.**

Use for:

* UPI
* Cards
* Payment links
* Orders
* Subscriptions
* Refunds
* Webhooks

Razorpay provides REST APIs, sandbox/test mode and Postman collections for API testing.

**Website:** https://razorpay.com/

### Other options

* Stripe
* PayPal
* Cashfree
* PhonePe
* PayU

### Recommendation

India-focused:

```text
Razorpay
```

International:

```text
Stripe
```

---

# 📍 MAPS & LOCATION

| Tool                 | Use                     |
| -------------------- | ----------------------- |
| Google Maps Platform | Maps + places + routes  |
| Mapbox               | Maps + navigation       |
| OpenStreetMap        | Open map data           |
| Leaflet              | Web maps                |
| OpenRouteService     | Routing                 |
| Geoapify             | Geocoding/maps          |
| Nominatim            | OpenStreetMap geocoding |

### Typical stack

```text
React
+
Leaflet
+
OpenStreetMap
+
OpenRouteService
```

Cheap/open-source oriented.

---

# 📱 SMS, WHATSAPP & COMMUNICATION

## Twilio

Use for:

* SMS
* Voice
* WhatsApp
* Phone calls
* Verification
* Messaging

Twilio provides REST APIs and SDKs for communications functionality including messaging and voice.

**Website:** https://www.twilio.com/

### Other options

* WhatsApp Cloud API
* Vonage
* MessageBird
* Firebase Cloud Messaging

---

# 📧 EMAIL

| Tool       | Use                     |
| ---------- | ----------------------- |
| Resend     | Developer-focused email |
| SendGrid   | Transactional email     |
| Mailgun    | Email API               |
| Amazon SES | Large-scale email       |
| Brevo      | Email + marketing       |

### Hackathon recommendation

```text
Resend
```

for simple transactional emails.

---

# 📦 FILE & OBJECT STORAGE

| Tool             | Best for                 |
| ---------------- | ------------------------ |
| Supabase Storage | Full-stack apps          |
| Firebase Storage | Firebase applications    |
| Cloudflare R2    | Object storage           |
| AWS S3           | Production-scale storage |
| Cloudinary       | Images/videos            |
| UploadThing      | Web applications         |

### Store

* Images
* PDFs
* Videos
* User uploads
* AI-generated files
* Dataset files

---

# ⚡ REALTIME

## Supabase Realtime

Use for:

* Live dashboards
* Chat
* Collaborative applications
* Notifications
* Live status

## Firebase

Excellent for:

* Mobile apps
* Realtime data
* Notifications

## WebSockets

Use when you need complete control.

Other options:

* Socket.IO
* Ably
* Pusher

---

# 🚀 DEPLOYMENT

## Vercel

Best for:

* Next.js
* React
* Serverless functions
* Full-stack web applications

Vercel provides functions, CDN, AI SDK, AI Gateway, analytics, integrations and deployment tooling.

---

## Netlify

Best for:

* Static websites
* React
* Frontend applications
* Serverless functions

---

## Cloudflare

Use for:

* Workers
* Pages
* R2
* D1
* KV
* Queues
* AI
* Edge applications

Cloudflare currently provides compute, storage, databases, queues, AI inference and other primitives through its developer platform.

---

## Other deployment platforms

* Render
* Railway
* Fly.io
* AWS
* Google Cloud
* Azure
* DigitalOcean
* Hugging Face Spaces

---

# 🐳 CONTAINERS

## Docker

Use Docker when:

* Environment consistency matters
* You have multiple services
* You need reproducible deployment
* Your project has complicated dependencies

Example:

```text
Frontend
   ↓
Backend
   ↓
Database
   ↓
AI Service
```

can become:

```text
docker-compose
 ├── frontend
 ├── backend
 ├── database
 └── ai-service
```

Docker provides containerization, Compose and deployment-oriented tooling.

---

# 🔧 DEVELOPER TOOLS

## Version Control

* Git
* GitHub
* GitLab
* Bitbucket

GitHub supports planning, collaboration, repositories, CI/CD and the broader software development lifecycle.

## API tools

* Postman
* Bruno
* Insomnia
* Hoppscotch
* curl

## Terminals

* PowerShell
* Bash
* Zsh
* Windows Terminal

## Package managers

### JavaScript

* npm
* pnpm
* yarn
* bun

### Python

* pip
* uv
* poetry
* conda

### Java

* Maven
* Gradle

---

# 🎨 UI / UX / DESIGN

## Figma

Use for:

* Wireframes
* UI design
* Prototypes
* Design systems
* Developer handoff
* Plugins
* REST API integrations

Figma provides plugin APIs, widget APIs, REST APIs and an Embed Kit.

---

## Canva

Use for:

* Presentation
* Posters
* Social media
* Pitch graphics
* Certificates
* Demo visuals

---

## UI Libraries

### React

* shadcn/ui
* Material UI
* Chakra UI
* Ant Design
* Radix UI

### CSS

* Tailwind CSS
* Bootstrap
* CSS Modules

---

# 🧪 TESTING

## API

* Postman
* Bruno

## Frontend

* Playwright
* Cypress
* Vitest
* Jest

## Backend

* JUnit
* PyTest
* Jest
* Supertest

## Load testing

* k6
* Apache JMeter
* Locust

Postman supports integration, end-to-end, regression and performance-oriented API testing workflows.

---

# 📊 ANALYTICS & MONITORING

## Sentry

Use for:

* Error tracking
* Exceptions
* Performance monitoring
* Debugging

Sentry exposes APIs for programmatic access to organizations, teams and platform data.

---

## PostHog

Use for:

* Product analytics
* Event tracking
* Feature flags
* Session replay
* Experiments

---

## Other

* Google Analytics
* Firebase Analytics
* LogRocket
* OpenTelemetry
* Grafana
* Prometheus

---

# 🔄 AUTOMATION & WORKFLOWS

| Tool           | Use                       |
| -------------- | ------------------------- |
| n8n            | Workflow automation       |
| Zapier         | SaaS automation           |
| Make           | Visual automation         |
| GitHub Actions | CI/CD                     |
| Cron           | Scheduled jobs            |
| Webhooks       | Event-driven integrations |

### Example

```text
Payment received
       ↓
Webhook
       ↓
Backend
       ↓
Database
       ↓
Email
       ↓
Notification
```

---

# 🧑‍💻 AI CODING TOOLS

## General

* ChatGPT
* Claude
* Gemini
* GitHub Copilot

## Agentic coding

* Claude Code
* Cursor
* Windsurf
* Cline
* Roo Code
* OpenCode

## IDEs

* VS Code
* IntelliJ IDEA
* Android Studio
* Cursor

### Hackathon rule

Don't blindly accept AI-generated code.

Use AI for:

```text
Architecture
↓
Boilerplate
↓
Debugging
↓
Documentation
↓
Refactoring
```

But **you own the final implementation**.

---

# 🧩 MCP & AI AGENTS

## MCP

Model Context Protocol allows AI applications to connect models with external tools and data.

Useful for:

* GitHub
* Databases
* Files
* APIs
* Browsers
* Developer tools

### Agent architecture

```text
User
 ↓
LLM
 ↓
Agent
 ├── Search
 ├── Database
 ├── API
 ├── Calculator
 ├── Files
 └── External tools
```

### Useful ecosystems

* MCP servers
* LangChain
* LangGraph
* LlamaIndex
* CrewAI
* AutoGen
* OpenAI Agents
* Vercel AI SDK

---

# 📚 FREE APIs

## General

### Countries

https://restcountries.com/

### Weather

* Open-Meteo
* WeatherAPI

### Maps

* OpenStreetMap
* Nominatim
* OpenRouteService

### Finance

* Frankfurter
* CoinGecko

### Public information

* Wikipedia API
* GitHub API
* Reddit API

### Development

* GitHub API
* npm registry
* PyPI API

### Fake/testing data

* JSONPlaceholder
* ReqRes
* DummyJSON
* Faker

---

# 📦 OPEN-SOURCE RESOURCES

## GitHub

Search for:

```text
awesome-*
starter-template
boilerplate
example
hackathon
open-source
```

## Hugging Face

Search:

```text
Models
Datasets
Spaces
```

## Libraries

* npm
* PyPI
* Maven Central
* Docker Hub

---

# 🛡️ SECURITY

## Never commit

```text
.env
API keys
private keys
passwords
database credentials
JWT secrets
service-account JSON
SSH private keys
```

## Use

```text
.env
.env.local
GitHub Secrets
Vercel Environment Variables
Cloudflare Secrets
Supabase secrets
```

### Example

```env
OPENAI_API_KEY=...
DATABASE_URL=...
SUPABASE_KEY=...
```

Add:

```gitignore
.env
.env.*
!.env.example
```

---

# 🔐 API SECURITY CHECKLIST

Before demo:

* [ ] API keys are not in GitHub
* [ ] Frontend does not expose secret keys
* [ ] Backend validates input
* [ ] Authentication is enabled
* [ ] Database permissions are configured
* [ ] CORS is configured
* [ ] Rate limits considered
* [ ] Webhooks verify signatures
* [ ] Uploaded files are validated
* [ ] Debug endpoints disabled

---

# 🏆 HACKATHON WORKFLOW

## Phase 1 — Understand

```text
Problem
 ↓
Users
 ↓
Pain point
 ↓
Existing solutions
 ↓
Gap
```

---

## Phase 2 — Architecture

Decide:

```text
Frontend
Backend
Database
AI
APIs
Authentication
Deployment
```

Example:

```text
React
 +
Supabase
 +
Gemini
 +
Razorpay
 +
Vercel
```

---

# Phase 3 — MVP

Build only:

```text
Core problem
↓
Core feature
↓
Working demo
```

Do NOT waste 8 hours building:

* Admin panels
* Complex animations
* Ten authentication methods
* Twenty AI agents
* Microservices
* Kubernetes
* Fancy dashboards

If the core feature doesn't work, all of that is garbage.

---

# Phase 4 — Integrations

Add only integrations that strengthen the solution.

Example:

```text
AI
+
Maps
+
Payments
+
Notifications
```

Not:

```text
AI
+
Blockchain
+
AR
+
VR
+
IoT
+
10 APIs
```

unless the problem actually requires them.

---

# Phase 5 — Testing

Test:

```text
Happy path
 ↓
Invalid input
 ↓
API failure
 ↓
No internet
 ↓
Empty database
 ↓
Authentication failure
 ↓
Rate limit
```

---

# Phase 6 — Deployment

Recommended:

```text
GitHub
   ↓
GitHub Actions
   ↓
Vercel / Cloudflare
   ↓
Production
```

---

# Phase 7 — Demo

Your demo should answer:

### 1. What problem?

### 2. Who has it?

### 3. Why existing solutions fail?

### 4. What did you build?

### 5. How does it work?

### 6. What makes it different?

### 7. What is the impact?

### 8. Can it scale?

---

# ⚡ 24-HOUR HACKATHON STRATEGY

## Hour 0–2

```text
Problem
Architecture
UI sketch
Technology selection
```

## Hour 2–6

```text
Backend
Database
Authentication
Core API
```

## Hour 6–12

```text
Frontend
Core functionality
AI integration
```

## Hour 12–16

```text
Integration
Testing
Bug fixing
```

## Hour 16–20

```text
Deployment
Demo data
UI polishing
```

## Hour 20–24

```text
Presentation
Video
README
Final testing
Backup
```

---

# 🔥 RECOMMENDED DEFAULT HACKATHON STACK

For a modern AI web application:

```text
Frontend
────────
Next.js / React
Tailwind CSS
shadcn/ui

Backend
───────
Next.js API routes
or
FastAPI

Database
────────
Supabase PostgreSQL

Authentication
──────────────
Supabase Auth

AI
──
Gemini / OpenAI

Alternative AI
───────────────
Groq / OpenRouter

AI Models
─────────
Hugging Face / Replicate

Storage
───────
Supabase Storage

Maps
────
Google Maps / Mapbox

Payments
────────
Razorpay

Email
─────
Resend

Communication
─────────────
Twilio

Testing
───────
Postman / Playwright

Monitoring
──────────
Sentry

Analytics
─────────
PostHog

Version Control
───────────────
GitHub

Deployment
──────────
Vercel

Containerization
────────────────
Docker
```

---

# 🧠 THE 10-TOOL RULE

During a hackathon, try to keep your primary stack around:

```text
1. Frontend
2. Backend
3. Database
4. Authentication
5. AI
6. One or two external APIs
7. Deployment
8. GitHub
9. Testing
10. Monitoring
```

More tools ≠ better project.

More unnecessary dependencies = more ways to fail.

---

# 🧰 TOOL SELECTION MATRIX

Before adding a tool, ask:

| Question                         | Yes/No |
| -------------------------------- | ------ |
| Does it solve a real problem?    |        |
| Is there a simpler alternative?  |        |
| Does it have a usable API?       |        |
| Does it have a free/test tier?   |        |
| Can we integrate it quickly?     |        |
| Does it require credit card/KYC? |        |
| Is it reliable enough for demo?  |        |
| Can we replace it if it fails?   |        |

If most answers are **No → don't use it.**

---

# 🔑 API KEY MANAGEMENT

Create:

```text
.env.example
```

Example:

```env
OPENAI_API_KEY=
GEMINI_API_KEY=
SUPABASE_URL=
SUPABASE_ANON_KEY=
RAZORPAY_KEY_ID=
RAZORPAY_KEY_SECRET=
```

Then keep the real values in:

```text
.env
```

Never commit `.env`.

---

# 📁 RECOMMENDED GITHUB REPOSITORY

```text
hackathon-developer-arsenal/
│
├── README.md
│
├── ai/
│   ├── llm.md
│   ├── vision.md
│   ├── speech.md
│   ├── image-generation.md
│   ├── video-generation.md
│   ├── embeddings.md
│   └── agents.md
│
├── apis/
│   ├── search.md
│   ├── maps.md
│   ├── payments.md
│   ├── communication.md
│   ├── email.md
│   └── public-apis.md
│
├── backend/
│   ├── supabase.md
│   ├── firebase.md
│   ├── databases.md
│   ├── authentication.md
│   └── storage.md
│
├── frontend/
│   ├── react.md
│   ├── nextjs.md
│   ├── ui-libraries.md
│   └── css.md
│
├── devtools/
│   ├── git.md
│   ├── github.md
│   ├── postman.md
│   ├── docker.md
│   └── testing.md
│
├── deployment/
│   ├── vercel.md
│   ├── netlify.md
│   ├── cloudflare.md
│   └── cloud.md
│
├── design/
│   ├── figma.md
│   └── canva.md
│
├── security/
│   └── api-security.md
│
├── guides/
│   ├── hackathon-workflow.md
│   ├── architecture.md
│   ├── mvp.md
│   ├── debugging.md
│   └── presentation.md
│
└── templates/
    ├── .env.example
    ├── README-template.md
    ├── architecture-template.md
    └── presentation-template.md
```

---

# ⭐ PRIORITY LEVELS

Every tool in this repository should eventually receive one of these labels:

### 🟢 Tier 1 — Learn First

Tools you should know before entering a hackathon.

Examples:

* Git
* GitHub
* React
* APIs
* Postman
* Supabase
* Docker
* Vercel
* One LLM API

### 🟡 Tier 2 — Extremely Useful

* Firebase
* Hugging Face
* Replicate
* Razorpay
* Figma
* Sentry
* Cloudflare
* Playwright
* Redis

### 🟠 Tier 3 — Situation Dependent

* Twilio
* Maps APIs
* Vector databases
* LangGraph
* LlamaIndex
* n8n
* Kubernetes

### 🔴 Tier 4 — Don't Touch Unless Necessary

* Kubernetes
* Complex microservices
* Custom distributed systems
* Training huge models
* Complicated blockchain infrastructure

These can eat your entire hackathon.

---

# 🧭 FINAL RULE

A hackathon isn't a competition for:

> "Who used the most APIs?"

It is a competition for:

> **Who can turn a real problem into a convincing working solution fastest.**

Use this repository as an **arsenal**, not a checklist.

When a problem appears:

```text
Problem
  ↓
Required capability
  ↓
Search this guide
  ↓
Choose simplest reliable tool
  ↓
Integrate
  ↓
Test
  ↓
Ship
```

---

# 🔗 OFFICIAL DOCUMENTATION

Keep official documentation links beside every tool.

Major starting points:

* OpenAI — https://platform.openai.com/
* Gemini — https://ai.google.dev/
* Anthropic — https://docs.anthropic.com/
* Hugging Face — https://huggingface.co/docs
* Groq — https://console.groq.com/docs
* Supabase — https://supabase.com/docs
* Firebase — https://firebase.google.com/docs/
* GitHub — https://docs.github.com/
* Postman — https://learning.postman.com/
* Razorpay — https://razorpay.com/docs/api/
* Replicate — https://replicate.com/docs/
* ElevenLabs — https://elevenlabs.io/docs
* Docker — https://docs.docker.com/
* Cloudflare — https://developers.cloudflare.com/
* Twilio — https://www.twilio.com/docs/
* Figma — https://developers.figma.com/

---

# 🚧 MAINTENANCE RULE

Technology changes constantly.

For every tool, record:

```text
Tool:
Category:
Official Website:
Documentation:
API:
Free Tier:
Requires Card:
Requires KYC:
Authentication:
Main Use:
Alternative:
Last Checked:
```

Update this repository regularly.

**Never trust an old "free API list" blindly. Verify pricing, limits, authentication and availability from the provider's official documentation before the hackathon.**

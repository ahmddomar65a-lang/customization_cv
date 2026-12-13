<!-- Part of Ahmed's CV knowledge base (split for claude.ai Project uploads), sourced
verbatim from "Ahmed Mohamed Omar Base.md" (§4-§5). Do not edit Base.md from
here.
Siblings: kb-01-identity-positioning.md, kb-02-experience-telnova.md,
kb-03-experience-other.md, kb-04-education-skills.md,
kb-05a-projects-production.md, kb-05b-projects-personal.md,
kb-06-urls-tailoring-guide.md, kb-07-rules-fixed-lines.md.
This file covers: Education & Training (§4) and the full Technical Skills
inventory (§5). See kb-07-rules-fixed-lines.md for hard constraints,
notably: never claim Java proficiency (it's learning/exposure only), and
NestJS IS production experience as of July 2026 (TelNova orchestrator) with a
second NestJS system in the freelance Kubernetes contract (the Kubernetes tenant
orchestrator, Sep 2026 – Present, ongoing). Next.js is positioned as a
full-stack framework across frontend, backend API routes/server logic, and
containerized deployments; surface it in all three contexts whenever a JD rewards
Next.js breadth. -->

# Ahmed Mohamed Omar — Agent Knowledge Base (Part 4 of 8): Education & Skills

## 4. Education & Training

### Helwan University — B.Sc. Electronics & Communication Engineering
**Cairo · 2019 – 2024**

- Solid foundation in: digital systems, embedded hardware, signal processing,
  control systems, networking
- **Graduation Project:** Adaptive Traffic Control System using Deep
  Reinforcement Learning (DRL) and embedded Bluetooth/UART communication
  — bridges ML and hardware, the defining project of his academic career
  - Repo: https://github.com/AhmedMohamedomar74/adaptive-traffic-light-control-system

### ITI (Information Technology Institute) — MEARN Stack Intern
**Beni Suef · July – November 2024**

- Intensive 4-month bootcamp: Node.js, Express, REST APIs, PostgreSQL, MongoDB,
  Socket.IO
- Built multiple full-stack projects as part of curriculum
- **Graduation Project:** E-Share Book Platform (https://github.com/AhmedMohamedomar74/Eshare-Books) — real-time collaborative book sharing with Socket.IO, JWT + Google OAuth, Nodemailer
- Entry point into professional-grade web backend

---

## 5. Technical Skills — Full Inventory

### Languages
| Language | Level | Context |
|---|---|---|
| JavaScript | Advanced | Primary backend language at TelNova, all ITI projects |
| TypeScript | Advanced | ollimiTask (call campaign engine), nest-lab1 |
| Python | Proficient | FastAPI AI voice agent at TelNova, Solar-panel-tracking |
| C | Proficient | STM32, ATmega32, FreeRTOS projects, Snake game, Wave generator |
| C++ | Working | HomeAssistant (Arduino/ESP32), SmartHome_Project |
| SQL | Proficient | PostgreSQL with Sequelize ORM across multiple projects |
| Shell/Bash | Working | Embedded-Linux diploma tasks, Linux VPS administration, helm/kubectl automation flows |
| Java | Working | Spring Boot microservice (patient-management), Sprint-Boot tutorial |

### Frontend
- **Next.js as a full-stack framework** — used across the React frontend, the
  backend API routes / server-side handlers, and containerized deployments behind
  Traefik/Nginx. Multiple TelNova products shipped as Next.js apps
  (saas-frontend, al-safwa-frontend, internal_sales_frontend), plus the LiveKit
  Meeting app and the Task Board full-stack project
- Next.js 15 App Router (livekit-meeting — full-stack; saas-frontend / TelNova)
- Next.js 16 App Router (saas-frontend / Odoo SaaS Provisioning Platform UI,
  internal_sales_frontend / Odoo Multi-Product Provisioning frontend — TelNova)
- React 18 (livekit-meeting), React 19 (saas-frontend / internal_sales_frontend)
- HTML/CSS/JS (ITI e-commerce, Movie App, E-Share frontend-user)
- Vanilla JavaScript (ITI curriculum projects)

### Backend & APIs
- Node.js, Express.js (core stack — most projects); Express 5 (Task Board project)
- **Next.js backend** — Next.js API routes and server-side handlers used for the
  backend logic of multiple TelNova Next.js frontends (saas-frontend module
  selection, al-safwa-frontend AI voice console, internal_sales_frontend
  provisioning UI) and the LiveKit Meeting server-side token + room management.
  Position Next.js as a full-stack framework, not just a React renderer
- NestJS (real experience — TWO systems: TelNova's Odoo Multi-Product Provisioning
  Platform in production [modules, DI, guards/Passport, BullMQ, TypeORM/PostgreSQL]
  and the freelance Kubernetes tenant orchestrator [Kubernetes adapter,
  SSE event stream, plan-based provisioning, Sep 2026 – Present];
  nest-lab1 remains the learning repo)
- Prisma 7 ORM, Zod 4 (schema validation — Task Board project)
- Vitest + Supertest (automated API testing — 27 tests, Task Board project)
- Swagger/OpenAPI (API documentation — Task Board project)
- TypeORM (PostgreSQL entities/repositories — provisioning orchestrator)
- BullMQ (Redis-backed job queue + processors — provisioning orchestrator)
- node-ssh / ssh2 (programmatic SSH: exec, directory upload — remote deployments)
- Passport (local strategy + Redis-backed express-session)
- Joi (config/env validation)
- FastAPI (AI voice agent — production)
- Spring Boot 4.0.6 (patient-management microservice — working knowledge)
- Spring Data JPA + Hibernate (patient-management — PostgreSQL + H2 profiles)
- Jakarta Bean Validation (Spring Boot project)
- REST APIs, HTTP/HTTPS, WebSocket, Socket.IO, JWT
- SSE (Server-Sent Events — real-time tenant phase stream in the freelance Kubernetes orchestrator)
- RFC 7807 Problem Details error responses (structured `problem+json` API errors)
- OpenAPI 3.1 / Swagger (API contract + docs — tenant orchestrator)
- MVC architecture, modular design, clean service boundaries, layered architecture
- Paymob payment gateway integration
- Google OAuth (google-auth-library — E-Share Books, Simple_Lms)
- Strapi CMS integration
- Multer (file uploads), Nodemailer (email)
- bcryptjs (password hashing), crypto-js

### Frappe Framework
- Frappe Framework v16/v17 — DocType Engine, permissions, hooks, site management
- Frappe LMS — full LMS platform: courses, lessons, quizzes, certifications
- Frappe Docker — Docker Compose deployment, custom image builds, Traefik/SSL
- Frappe Payments app, Raven (chat), Commit app integration
- Frappe system design: monolithic architecture, request lifecycle, background workers

### Databases
- PostgreSQL + Sequelize ORM (Blog API, TelNova workloads)
- MongoDB + Mongoose (E-Commerce, E-Share, Saraha, Freelance project)
- MariaDB (Frappe LMS, Frappe Framework)
- Qdrant (vector database — RAG pipeline in AI voice agent)
- pgvector (PostgreSQL vector extension — Odoo 18 LLM platform DB image)
- PostgreSQL 17 (per-tenant instances in the multi-tenant Odoo 19 Kubernetes factory)

### Kubernetes & Container Orchestration
- **Kubernetes** — multi-tenant cluster design: namespaces + labels/annotations,
  StatefulSets, PVCs (volumeClaimTemplates), ClusterIP/NodePort services,
  startup/readiness/liveness probes, server-side apply (fieldManager, force/conflict
  handling) via `@kubernetes/client-node`
- **Helm** — chart AUTHORING, two charts owned: `odoo-tenant` (StatefulSets, rendered
  Secrets/ConfigMaps, PVCs, HTTPRoute) and `odoo-gateway` infra chart; values/
  templates/_helpers.tpl/NOTES.txt, per-tenant values, `helm template` → apply flow
- **Kubernetes Gateway API** — GatewayClass/Gateway/HTTPRoute, cross-namespace route
  attachment, `allowedRoutes` selectors (no ReferenceGrant needed for same-namespace
  backends)
- **Traefik gateway controller** — Gateway API provider, EntryPoint/listener port
  matching, PortUnavailable diagnosis
- **Containerized Next.js deployments** — Dockerized Next.js apps (saas-frontend,
  al-safwa-frontend, internal_sales_frontend, LiveKit Meeting) shipped behind
  Traefik / Nginx reverse proxies, with container networking on Linux VPS
- **Local clusters** — minikube/k3d for dev + validation
- **YAML** — manifests and chart authoring

### DevOps & Cloud
- Kubernetes-native **provisioning automation**: self-service tenant lifecycle REST
  API (create/update/suspend/resume/delete/scaling), plan-based auto-sizing
  (basic/standard/pro → resources, storage, worker counts), domain vs IP+port access
  modes, secrets generated once then masked in all responses — the freelance Kubernetes orchestrator
- Docker, Docker Compose (multi-container, per-tenant isolation)
- GitHub Actions (selective CI/CD pipeline — build/push/provision/deploy)
- Nginx (reverse proxy, per-subdomain SSL, wildcard DNS, container networking)
- Traefik (reverse proxy, Let's Encrypt SSL — Frappe LMS production)
- GHCR (GitHub Container Registry — Docker image registry for CI/CD)
- Linux VPS administration (Contabo VPS — production)
- AWS EC2, AWS CloudFormation (Odoo SaaS provisioning platform — parameterized templates)
- AWS SDK v3 for JavaScript/TypeScript (CloudFormation, EC2, S3 clients — async
  202-based provisioning API)
- Zod (runtime schema validation — provisioning API)
- Git, GitHub (version control — all projects)
- Celery (background task workers — Universal POS Bridge, Transcription service)
- Trivy (Docker image security scanning in CI — generic POS product)
- Odoo deployment tooling: click-odoo-update (checksum-based module updates),
  pylint-odoo lint stage, zero-touch deploy scripts with pg_dump backup rotation

### Embedded & IoT
- **Microcontrollers:** STM32F103C8 (Blue Pill), ESP32, ESP8266, ATmega32
- **RTOS:** FreeRTOS (task scheduling, prioritization — STM32, ATmega32)
- **Communication:** UART, I2C, MQTT (publish/subscribe), Bluetooth (graduation project), IR protocols
- **Protocols:** JSON-over-UART (STM32 JSON Nodes), MQTT topics, UDS (ISO 14229) for bootloader
- **Bootloader:** ATmega32 UART bootloader with UDS commands, page-by-page flash write, CRC integrity check
- **Sensors/Actuators:** LM35 (temperature), LDR (light), relay modules, IR remote / AC control
- **Libraries:** cJSON, Arduino framework
- **Tooling:** STM32CubeMX, Eclipse IDE, GCC ARM, Proteus simulation, Arduino IDE
- **Platform:** Home Assistant (dashboard config, MQTT broker, Mosquitto)

### AI & Integrations
- Gemini Live API (real-time streaming LLM)
- Groq STT (speech-to-text)
- Edge-TTS (text-to-speech)
- LiveKit (WebRTC real-time audio/video infrastructure)
- Deepgram (real-time transcription API — WebSocket-based, live captions/CC)
- faster-whisper (CTranslate2 CPU-optimized Whisper inference — int8 quantization, multi-model, batch processing)
- RAG Pipelines (retrieval-augmented generation with Qdrant)
- Frigate (computer vision, object detection — integrated via MQTT)
- AI agent authorization/gateway design (role-gated tool access, identity
  bridging, audit logging — Odoo staff assistant scope)
- Odoo `llm`/`llm_mcp_server` addon suite exposure (Anthropic, Gemini,
  Qdrant/pgvector, Mistral connectors via MCP)

### Storage & Messaging
- Redis (message broker — livekit-meeting Docker Compose)
- MinIO (S3-compatible object storage — recording pipeline)
- SeaweedFS (S3-compatible object storage — transcription service media,
  LMS lesson audio/video)

### Concepts & Practices
- Microservices decomposition, REST API design
- OOP, MVC pattern, layered architecture (Controller → Service → Repository)
- Multi-tenant SaaS architecture
- CI/CD pipeline ownership
- Schema design (relational + document stores)
- Real-time systems (Socket.IO, WebSocket, LiveKit, MQTT)
- Docker multi-stage builds, non-root container security
- Next.js as a full-stack framework (React frontend + server-side API routes +
  containerized apps behind reverse proxies)
- Spring Profiles (dev H2 / prod PostgreSQL)
- Frappe Framework architecture (DocType Engine, monolithic with service-oriented components)
- Frappe Docker deployment (custom images, Traefik proxy, automated SSL)

---

*See `kb-05a-projects-production.md` and `kb-05b-projects-personal.md` for
where each skill is demonstrated in project form. See
`kb-06-urls-tailoring-guide.md` for the condensed "skills rows" pool used to
build one-page CVs. See `kb-07-rules-fixed-lines.md` for hard constraints,
notably the Java-proficiency ban and the NestJS production-status rule.*

<!-- Part of Ahmed's CV knowledge base (split for claude.ai Project uploads), sourced
verbatim from "Ahmed Mohamed Omar Base.md" (§3, TelNova block). Do not edit
Base.md from here.
Siblings: kb-01-identity-positioning.md, kb-02-experience-telnova.md,
kb-03-experience-other.md, kb-04-education-skills.md,
kb-05a-projects-production.md, kb-05b-projects-personal.md,
kb-06-urls-tailoring-guide.md, kb-07-rules-fixed-lines.md.
This file covers: the TelNova Solutions experience entry (§3). See
kb-01-identity-positioning.md for identity/positioning context, and
kb-03-experience-other.md for the other three experience entries (Simple
Solutions Part-time ended Sep 2026, Freelance Backend & DevOps Engineer
current Sep 2026 – Present, Freelance Backend Developer, OFI). See
kb-05a-projects-production.md for the freelance Kubernetes reference entries
(Odoo Tenant Factory + NestJS Tenant Orchestrator + Next.js Control Panel, all
private). See kb-07-rules-fixed-lines.md for the hard constraints that apply
to how this experience is written up in any CV output (demo-not-production, no
client names, no seniority language, private repos never linked, no em dash,
etc.). TelNova dates: Nov 2025 – Sep 2026 (most recent full-time role). -->

# Ahmed Mohamed Omar — Agent Knowledge Base (Part 2 of 8): TelNova Experience

## 3. Professional Experience — TelNova Solutions

### TelNova Solutions — Software Engineer
**Remote · November 2025 – September 2026**

Full ownership of backend, DevOps, and AI integration for a growing SaaS platform.

#### AI Voice Agent
- Built Arabic-dialect AI call center **demo** (NOT production — never claim
  live/production traffic): FastAPI voice agent integrating LiveKit,
  Gemini Live API, Groq STT, and Edge-TTS; deployed on Contabo VPS
- Handles real-time bidirectional audio with STT → LLM → TTS pipeline
- **System design (his core contribution):** architected the agent as a
  microservice with a pluggable RAG knowledge-base layer — **integrated with
  Odoo and Frappe Helpdesk as the agent's knowledge base** (the integration
  shipped; the RAG/MCP components themselves were not his implementation —
  his role was the architecture and the integration, frame as design +
  integration, not "built the RAG pipeline")
- **Latency decision:** chose LiveKit's native voice-activity detection over a
  local VAD implementation — significantly faster voice-call responsiveness

#### Multi-tenant SaaS Architecture
- Designed multi-tenant isolation: one Docker container per tenant with unique
  env configs, per-subdomain routing via Nginx, automated SSL provisioning
  under `telnova.net`
- Wildcard DNS + per-subdomain SSL certificates on Linux VPS

#### CI/CD Pipeline
- Built selective GitHub Actions pipeline: build → push → provision → deploy
  stages targeting a private Docker registry
- Reduced deployment time by ~80%, eliminated manual SSH releases

#### Odoo 18 Image-Based CI/CD (odoo-mcp repo — July 2026)
- Built a fully image-based CI/CD for the TelNova Odoo 18 + LLM platform:
  push → lint (pylint-odoo) → build → push to private registry → scp staged
  release files → zero-touch `deploy.sh` on the server
- deploy.sh: waits for pg_isready, takes pg_dump backups (rotating, keep 10),
  runs `click-odoo-update` for checksum-based module updates (changed modules
  only), auto-installs newly added addons via psql introspection, bootstraps
  the DB on first deploy, health-checks the web port before finishing
- Runs on `pgvector/pgvector:pg16` (vector extension for the llm_pgvector
  addon); OCA dependencies pinned via pip requirements in the Dockerfile
- Created `telnova_base` meta module declaring standard apps (l10n_eg, CRM,
  Purchase, Inventory, Sales, Project) so server installs stay declarative
- Private repo under TelNova2025 org (not publicly linkable)

#### Microservices
- Architected decomposition of monolithic SaaS into independent REST APIs
  with clean service boundaries and zero cross-dependencies

#### MQTT + Computer Vision
- Developed MQTT microservice integrated with Frigate computer vision
- Detects PPE (safety equipment) violations in real-time
- Triggers automated alerts on violation events

#### Universal POS Bridge (ordering_products_service)
- Built a multi-tenant FastAPI microservice unifying Clover, standard Odoo,
  and custom Odoo POS backends behind one normalized REST API
- Tenant-based routing via `X-Tenant-Id`, credentials resolved from a
  tenant-management service — clients never handle raw provider credentials
- Redis caching for fast catalog reads; MongoDB for guest checkout carts,
  sync progress, and telemetry; Celery + Redis for background tenant-scoped
  catalog sync into embedding services
- Added WebSocket support (Redis pub/sub listener) for real-time guest
  checkout cart updates
- Private repo under TelNova2025 org (not publicly linkable)

#### AI Agent Gateway / Odoo Staff Assistant (odoo-mcp)
- Authored CTO-level technical scope for a staff-facing conversational AI
  assistant embedded in Odoo (NOVAÉLLE ClinicOS platform)
- Designed a security-first "model proposes, gateway disposes" architecture:
  the LLM never touches Odoo directly — every action is validated by role
  and identity at a gateway layer, closing prompt-injection/jailbreak risk
- Mapped assistant capabilities onto existing Odoo RBAC groups
  (reception/nurse/doctor/manager/accountant) with an identity-bridge design
  so the agent runs as the authenticated employee, with full audit logging
- Explored Odoo's `llm`/`llm_mcp_server` addon suite (Anthropic, Gemini,
  Qdrant/pgvector, Mistral integrations) as the reuse layer
- Shipped work on the LLM chat layer itself (July 2026): RTL rendering support
  for Arabic LLM messages, markdown processing in LLMThread, domain typing in
  LLMToolRecordRetriever — Arabic-facing AI product polish, not just scoping
- Built demo/eval datasets: gas-station operations module with a comprehensive
  dataset, maintenance/expansion project data, knowledge-base documents, and
  generator scripts for LLM assistant evaluation
- Shows AI-agent security/authorization design, not just integration —
  differentiator for AI Integration Engineer roles

#### Odoo SaaS Self-Service Provisioning Platform (cloudprationer-templates + saas-frontend)
- Built a **full-stack application** for automated Odoo SaaS client onboarding:
  the client picks Odoo modules (Accounting, POS, …) and submits company data
  and files (logo, Excel sheets) in the UI, and the system automatically
  provisions a dedicated EC2 machine for that client via CloudFormation,
  deploys Odoo with the selected modules, and binds it to a client subdomain
- **Backend (his core work):** Node.js/Express in **TypeScript** using
  **AWS SDK v3** (CloudFormation, EC2, S3 clients) — fully async API design:
  POST/PUT return `202 Accepted` immediately while uploads to S3 and
  CloudFormation stack creation run in the background; clients poll status
  endpoints (config status, `GET /status/:stackName` until CREATE_COMPLETE)
- Onboarding config CRUD keyed by userId: multipart form data + files merged
  into one `odoo-config.json` stored in S3; MongoDB (Mongoose) persistence,
  Zod validation, JWT auth, Multer uploads, Vitest tests
- Parameterized CloudFormation templates (instance type, AMI, key pair,
  security groups) — automates provisioning previously done by hand; part of
  the same "provision" stage referenced in the CI/CD pipeline work
- **Frontend:** Next.js 16 / React 19 + Tailwind module-selection onboarding UI
- Private repos under TelNova2025 org (not publicly linkable)

#### AI Call Center Frontend (al-safwa-frontend)
- Built the Next.js/React frontend for the Arabic AI voice call center,
  integrating `livekit-client`/`livekit-server-sdk` for the agent's web
  console — pairs with the FastAPI/LiveKit backend voice pipeline
- Shows full-stack ownership of the AI voice product, not backend-only

#### SaaS Platform Frontend (saas-frontend)
- Built the Next.js frontend for the multi-tenant SaaS platform, consuming
  the backend REST APIs described above — includes the Odoo module-selection
  onboarding UI of the provisioning platform (see block above)

#### Odoo Multi-Product Provisioning Platform (internal_sales_backend + internal_sales_frontend — July–August 2026)
- Built a **NestJS (TypeScript) production service** that provisions Odoo-based
  products onto client machines **over SSH**: an 8-step pipeline (validate/lock
  → generate secrets → render deployment bundle → upload via SSH → docker
  login + compose up with Traefik → install Odoo modules → verify → notify)
- **Grew from a single POS product into a multi-product platform** (Aug 2026):
  now provisions multiple app types from one orchestrator — generic POS
  (KOOL POS Base, KOOL POS STRX client variants) and Clinic ERP — with a
  **new Next.js provisioning frontend** added on top of the backend
- **BullMQ job queue** with a dedicated processor runs provisioning jobs;
  per-step status tracking with a retry API; a ReconciliationService resumes
  interrupted jobs on application bootstrap (reliability by design)
- SSH layer on node-ssh/ssh2 (connect, ensureRemoteDir, uploadDirectory,
  exec); a log parser streams Odoo install output into live step updates
- TypeORM + PostgreSQL (clients, provisioning jobs), Passport local auth with
  Redis-backed sessions, Joi-validated config, an encryption service for
  client secrets, and nodemailer notifications
- CI/CD with Docker (non-root container user) and Traefik compose files
- **This is real production NestJS experience** — supersedes the old
  "NestJS = learning only" rule (nest-lab1 remains the learning repo)
- Private repos under TelNova org (not publicly linkable)

#### White-Label Odoo Product Line (hosney-pos-generic, generic-pos-laundry, Clinic-ERP-System — July–August 2026)
- Extended the original white-label POS conversion (see CI/CD block above)
  into a small **product line across verticals**: a laundry POS variant and
  a **Clinic ERP System** product, each with JSON-configured branding and
  Arabic-language activation, deployed the same way (Docker + Traefik,
  GitHub Actions CI)
- Shows the white-labeling pattern was reusable, not a one-off — each new
  vertical reuses the same generic/branding architecture
- Private repos under TelNova org (not publicly linkable)

#### Generic POS Product (hosney-pos-generic — July 2026)
- Converted a customer-specific Odoo POS customization (Hosney restaurant)
  into a generic white-label product: configurable restaurant name, logo,
  and branding instead of hardcoded client assets
- Led a 4-phase repository cleanup — addon directory consolidation and full
  dependency resolution so all modules are cleanly installable
- Built CI with Trivy Docker-image security scanning and a self-contained
  image: default Odoo config baked in, entrypoint script manages runtime
  configuration
- Production setup with Docker Compose + Traefik (`generic-pos.telnova.net`)
- Private repo under TelNova2025 org (not publicly linkable)

#### Infrastructure
- Provisioned and maintained production Nginx reverse proxy
- Per-subdomain SSL, wildcard DNS, container networking on Linux VPS

#### Node.js / CMS APIs
- Built Node.js/Express REST APIs for a live events platform using Strapi CMS
- Collaborated with frontend teams on API contracts and integration specs

#### Database Design
- Designed and optimized PostgreSQL and MongoDB schemas
- Focus on data integrity, query performance, and scalability across
  multi-tenant production workloads

---

*TelNova ended September 2026; it is Ahmed's most recent full-time role. The
freelance Kubernetes + NestJS + Next.js project is a current freelance contract
(Sep 2026 – Present, sole current role) — it is listed under Experience as a
freelance entry, never under Projects, and the client/employer name is never
written in CV output. Reference detail lives under
`kb-05a-projects-production.md`. See `kb-03-experience-other.md` for Simple
Solutions (Part-time, ended Sep 2026), the freelance contract, Freelance Backend
Developer, and OFI. See `kb-06-urls-tailoring-guide.md` for guidance on which of
these blocks to emphasize per role type, and ready-made paragraphs. See
`kb-07-rules-fixed-lines.md` for hard constraints (client names, demo framing,
private-repo linking, em-dash ban) that govern how this content may be used in
generated output.*

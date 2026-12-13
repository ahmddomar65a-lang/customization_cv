<!-- Part of Ahmed's CV knowledge base (split for claude.ai Project uploads), sourced
verbatim from "Ahmed Mohamed Omar Base.md" (§6, production/flagship project
categories). Do not edit Base.md from here.
Siblings: kb-01-identity-positioning.md, kb-02-experience-telnova.md,
kb-03-experience-other.md, kb-04-education-skills.md,
kb-05a-projects-production.md, kb-05b-projects-personal.md,
kb-06-urls-tailoring-guide.md, kb-07-rules-fixed-lines.md.
This file covers §6 project categories: Production (TelNova), the freelance
Kubernetes App-Hosting Platform (detail reference for the Experience
entry; the project itself is freelance, listed under Experience in every CV
with NO client/employer name, and NOT under Projects), Full-Stack Projects,
Frappe LMS Projects, and AI/Transcription Projects (incl. the Java Spring Boot
entries that appear under that heading in the source). See
kb-05b-projects-personal.md for Backend, Embedded/IoT, and Learning/Training
project categories, plus the private-business bilingual Odoo LLM maintenance
product (under development; never link, never production claims).
See kb-07-rules-fixed-lines.md for hard constraints —
notably: the AI voice call center is a demo, never call it production; the
freelance Kubernetes Odoo factory + orchestrator work is ongoing freelance
work (Sep 2026 – Present), both repos stay private and unlinked, and the
client/employer name is NEVER written in any CV output; the Task Board
project is never called an "assessment"; private repos (marked below) are
never linked in CV output — this includes both freelance repos; never name
TelNova client names (Hosney, NOVAÉLLE) — say "a restaurant client" / "a
clinic platform" instead. -->

# Ahmed Mohamed Omar — Agent Knowledge Base (Part 5a of 8): Projects — Production, Flagship & Freelance Reference

## 6. Projects — Full Details (Part 1 of 2)

### Freelance Reference (Kubernetes App-Hosting Platform) ⚠️ Freelance Experience entry — NEVER under Projects in CV output

> The projects below are the underlying technical detail behind Ahmed's
> freelance `Backend & DevOps Engineer` Experience entry (Sep 2026 – Present,
> the sole current role). They live here as reference detail for the agent to
> write the freelance Experience bullets; in the CV itself they are summarized
> under Experience as a freelance entry with NO client/employer name in the
> line. Use Building/Designing/Adding/Built verbs. All repos are private and
> never appear in any link block. Never claim "production" / "live traffic" /
> "serving customers" about this. The project is full-stack: Helm/Kubernetes
> cluster side + NestJS backend control plane + Next.js (React full-stack
> framework) control-panel frontend + custom Odoo application code that ships
> inside the tenant image.

#### Production (TelNova)

#### Arabic AI Voice Call Center (demo)
- **Stack:** FastAPI, LiveKit, Gemini Live API, Groq STT, Edge-TTS, Qdrant, Python
- **Infra:** Contabo VPS, Docker, Nginx
- **What it does:** Full Arabic-dialect AI call center demo — STT → LLM (Gemini) → TTS
  pipeline with a RAG knowledge-retrieval layer (⚠️ demo, NOT live production traffic)
- **His design contributions:** microservice architecture with a pluggable RAG
  knowledge-base layer — integrated with Odoo and Frappe Helpdesk as the agent's
  knowledge base; decision to use LiveKit-native voice-activity detection instead
  of a local VAD — major call-latency win
- **Highlight:** Arabic dialect support, real-time audio, AI-system design
  (RAG/MCP-aware architecture), latency engineering

#### Multi-tenant SaaS Platform
- **Stack:** Docker Compose, Nginx, GitHub Actions, Linux
- **What it does:** Isolated containers per tenant, per-subdomain Nginx routing,
  automated SSL under `telnova.net`, selective CI/CD pipeline
- **Highlight:** ~80% deployment time reduction, zero manual SSH releases

#### MQTT PPE Detection Microservice
- **Stack:** Python, MQTT, Frigate (CV)
- **What it does:** Listens to Frigate detections via MQTT, fires automated alerts
  when PPE violations detected in camera feeds
- **Highlight:** Real-time IoT/CV bridge in a backend service

---

### Freelance Reference (Kubernetes App-Hosting Platform) ⚠️ Freelance Experience entry — NEVER under Projects in CV output; NEVER name the client

> The projects below are the underlying technical detail behind Ahmed's
> freelance `Backend & DevOps Engineer` Experience entry (Sep 2026 – Present,
> the sole current role). They live here as reference detail for the agent to
> write the freelance Experience bullets; in the CV itself they are summarized
> under Experience as a freelance entry with NO client/employer name in the
> line. Use Building/Designing/Adding/Built verbs. All repos are private and
> never appear in any link block. Never claim "production" / "live traffic" /
> "serving customers" about this. The project is full-stack: Helm/Kubernetes
> cluster side + NestJS backend control plane + Next.js (React full-stack
> framework) control-panel frontend + custom Odoo application code.

#### Odoo Tenant Factory — Kubernetes + Helm (Freelance Reference)
- **Repo:** private (never link; also never name the org or client in CV output)
- **Stack:** Kubernetes, Helm (author of 2 charts), Odoo 19, PostgreSQL 17, Docker,
  Kubernetes Gateway API, Traefik gateway controller, custom Odoo addons
- **What it does:** multi-tenant Odoo provisioning "factory" — one Helm release =
  one isolated tenant namespace (Odoo + PostgreSQL StatefulSets, Secrets, ConfigMaps,
  PVCs); a single shared Odoo image reused by every tenant, tenants differing only by
  per-tenant values
- **Details:** `setup_company` addon drives first-boot company profile + admin password
  from `company.json` via post_init_hook; `business_types.json` maps business type →
  module set (restaurant, hotel, retail, manufacturing, services); `entrypoint.sh` runs
  `odoo --init` on first boot, demo data off; Gateway API with Traefik controller,
  cross-namespace HTTPRoutes, `/websocket` → 8072, per-tenant subdomain
- **Highlight:** turns per-client manual setup into a Helm release per tenant — the
  reusable "app factory" the orchestrator drives; Kubernetes + Helm authoring depth

#### Odoo Tenant Orchestrator — NestJS Control Plane (Freelance Reference)
- **Repo:** private (never link; also never name the org or client in CV output)
- **Stack:** NestJS (TypeScript), @kubernetes/client-node, helm template, BullMQ + Redis,
  SSE, JWT, Swagger/OpenAPI 3.1, RFC 7807, SQLite (dev) / K8s annotations (prod)
- **What it does:** REST API automating the full tenant lifecycle (create → ready →
  suspend/resume → delete) against the cluster — replaces manual helm operations;
  plan tiers (basic/standard/pro) auto-derive resources, storage and worker counts;
  domain vs IP+port access; server-generated passwords shown once, masked everywhere
- **Details:** hybrid deploy — `helm template` then **server-side apply** via
  `@kubernetes/client-node` (fieldManager: tenant-controller); per-tenant BullMQ+
  Redis reconcile worker with retry/backoff; SSE stream of phase transitions;
  `{ data, meta }` envelope + cursor pagination
- **Highlight:** end-to-end Kubernetes provisioning automation as a product; 100+
  automated tests; NestJS + K8s depth

#### Next.js Control Panel — Frontend (Freelance Reference)
- **Repo:** private (never link; also never name the org or client in CV output)
- **Stack:** Next.js 15 (App Router, React 19), TypeScript, react-hook-form, Zod
  (client-side validation against the same contracts the backend exposes),
  Jest unit tests + Playwright e2e + axe accessibility scans
- **What it does:** companion UI for the NestJS orchestrator — admin login,
  tenant list and detail screens, create / resume / suspend / delete flows,
  live SSE-driven phase timeline, plan-tier selection, copyable one-time
  password reveal
- **Details:** runs as a second container alongside the API in dev
  (`web` on port 3001, `orchestrator` on port 3000); consumes the NestJS
  `/api/v1/tenants*` surface
- **Highlight:** the frontend half of the freelance project — completes the
  full-stack build (cluster side + NestJS backend + Next.js control panel)

#### Freelance Reference — Combined Entry (for the generic / NaukriGulf / Wuzzuf CV Experience entry)
- **Repo:** private (never link — all repos; also never name the org or client
  in CV output)
- **Stack:** Kubernetes, Helm (authored 2 charts), Odoo 19, PostgreSQL 17,
  Gateway API, Traefik, NestJS, Next.js 15 (React full-stack framework), React 19,
  TypeScript, Python, @kubernetes/client-node, BullMQ, Redis, SSE,
  Swagger/OpenAPI 3.1, JWT
- **What it is:** The technical detail behind the freelance Experience entry. In
  the CV it appears under Experience with a freelance label and NO client/
  employer name; bullets cover the project as a full-stack build
  (Helm/Kubernetes cluster side, NestJS backend control plane, Next.js
  control-panel frontend, and custom Odoo Python addons). Lead with Helm/K8s
  depth; follow with the NestJS control plane; surface the Next.js frontend
  and the Odoo addons as supporting bullets. Use "Building" / "Designing"
  verbs. Never name the client. Never claim production/live without evidence.
  Never link.

---

### Full-Stack Projects

#### Task Board — Full-Stack Team Task Management App ⭐ (July 2026)
- **Repo:** private — no public link yet
- **Stack:** Node.js 22, TypeScript, Express 5, PostgreSQL 16, Prisma 7, Zod 4 (backend);
  Next.js (App Router), TypeScript, Tailwind CSS 4 (frontend); Vitest + Supertest
- **Date:** July 2026
- **Type:** Full-stack team task-management app (per-project Kanban board)
- **⚠️ Framing rule (user-confirmed 2026-08-05):** this was originally built to a
  take-home brief, but NEVER present it as an "assessment" or "technical task" in any
  CV/cover letter/email output. Frame it purely as a personal full-stack project that
  proves hands-on skill with this exact stack (Express 5, Prisma, Zod, Next.js, real
  automated testing) — the same way any other project in this Base is framed. The
  origin story is internal context only, not CV language.
- **What it does:** Authenticated users create projects, add members, and manage tasks
  (TODO/IN_PROGRESS/DONE, LOW/MEDIUM/HIGH priority) on a per-project board; 2 roles
  (ADMIN/MEMBER) with role- and membership-scoped access control
- **Architecture:** modules-based backend (`routes → controller → service (+validation)`
  per domain: auth, users, projects, tasks, mail); services never touch `req`/`res`,
  making them independently testable; `app.ts` has no `listen()` so the whole app is
  testable via Supertest
- **Auth:** custom dual-secret JWT scheme (`Authorization: <ROLE> <token>`, not standard
  Bearer) — register/login, email verification, refresh, forgot/reset password
- **Testing:** 27 automated tests (Vitest + Supertest) covering RBAC, membership-scoped
  404s (never leaking existence of inaccessible resources to unauthorized users),
  assignee/membership validation, pagination, and creator/assignee/admin permission
  boundaries
- **Documented architecture decision:** explicitly reasoned that project creation and
  membership management must be Admin-only (a Member-created project would otherwise
  have no path to gain members) and wrote it up in the README, not just implemented
  silently
- **Extras shipped:** Swagger/OpenAPI docs at `/api/docs`, pagination + creation-date
  sorting, centralized error handling, ERD diagram, full API reference doc
- **Highlight:** proves hands-on production-grade skill with the whole stack (Express 5,
  Prisma, Zod, Next.js) end to end: test coverage, documented trade-offs, RBAC/security
  thinking (info-leak-safe 404s), and complete project hygiene (README, .env.example,
  seed data, API docs) — not just "it works"

#### LiveKit Meeting App ⭐ (June 2026)
- **Repo:** https://github.com/AhmedMohamedomar74/livekit-meeting ⚠️ NOT READY TO PUBLISH — do not include GitHub link in any CV output
- **Context:** Built as the meeting-app MVP for the Simple Solutions part-time
  role (see kb-03-experience-other.md) — moderator capabilities were the core requirement
- **Stack:** TypeScript, Next.js 15 (App Router), React 18, livekit-client 2.19, livekit-server-sdk, @livekit/components-react, @livekit/krisp-noise-filter, @livekit/track-processors, Redis, MinIO, Docker Compose, pnpm, Vitest, Datadog
- **Date:** May–June 2026
- **Type:** Full-stack video conferencing app
- **What it does:** Complete WebRTC video conferencing platform — Next.js frontend with LiveKit Components, server-side token generation and room management via API routes, AI noise cancellation (Krisp), keyboard shortcuts (tinykeys), Datadog browser monitoring
- **Infrastructure:** 5-service Docker Compose setup — LiveKit SFU media server, Redis (message broker), LiveKit Egress (recording worker), MinIO (local S3-compatible storage for recordings), Next.js app — all on host networking for WebRTC UDP port range
- **Recording pipeline:** Room composite recording → MinIO/S3 via LiveKit Egress; S3-compatible with configurable endpoint
- **Moderation system:** Moderation panel with invite link functionality, waiting room, pending participant notifications, room state management, LiveKit webhook handler for room state and participant cleanup
- **Transcription:** Deepgram transcription API with WebSocket support and session management; real-time captions/CC
- **Testing:** Vitest unit tests
- **Highlight:** Shows full-stack depth (Next.js + API routes), WebRTC infrastructure knowledge, Docker multi-service orchestration, AI audio processing, real-time transcription

---

### Frappe LMS Projects

#### Simple_Lms — Customized Frappe LMS ⭐ (May–July 2026, ongoing)
- **Repo:** https://github.com/AhmedMohamedomar74/Simple_Lms
- **Context:** Core deliverable of the Simple Solutions part-time backend role
  (see kb-03-experience-other.md), started May 20, 2026 — Ahmed proposed Frappe LMS as the platform
- **Stack:** Python, Frappe Framework v16/v17, JavaScript, Vue.js, MariaDB, Redis, Docker, GitHub Actions, GHCR
- **Date:** May 2026 – present
- **Type:** Customized open-source Learning Management System (fork of `frappe/lms`)
- **What it does:** Full LMS platform — course creation, lessons, quizzes, certifications, student management, live classes, discussion forums
- **Custom backend modules (June–July 2026):**
  - Quiz module — full CRUD for quizzes/questions, quiz updates with in-place question handling
  - Question Bank API — CRUD, file-upload question type, attachment upload/download endpoints
  - Homework module — creation/validation, student submissions with grading, resubmission blocking, all-questions-answered enforcement, file-upload handling; Postman collections
  - Private lesson-media handling — private media URL management, upload/serve resource endpoints, lesson content serialization
  - Auto-transcription pipeline — lesson audio/video uploads auto-sent to the faster-whisper transcription microservice over a shared Docker network (async two-service integration)
- **Auth & API:**
  - Google OAuth login with role-based access (parent, student roles); user profile returned in login response; retry login
  - Phone-number authentication (signup/login forms)
  - Pagination across courses/mobile/quiz endpoints; enrollment/user-courses endpoints
- **Localization:** Arabic .po translations, removed hardcoded English strings
- **Platform customizations:**
  - Added Commit app for version-controlled development workflow
  - Added Payments app (Frappe Payments) for monetization
  - Added Raven app (Frappe chat/messaging) for real-time communication
- **CI/CD & DevOps:**
  - Custom GitHub Actions CI/CD pipeline with self-hosted runner
  - Docker build with caching optimizations, automated push to GHCR
  - Custom build workflow: generates `apps.json`, builds Docker image, deploys via Docker Compose
  - SSH deploy workflow: secure env bootstrap (generated passwords), first-deploy site creation, dynamic service recreation
- **Deployment:** Production deployment at `dev.scolair.site` using Frappe Docker, custom Docker image `ghcr.io/ahmedmohamedomar74/simple_lms`, Traefik reverse proxy with Let's Encrypt SSL, 9 Docker services (backend, frontend, websocket, scheduler, queue-short/long, MariaDB, Redis cache/queue)
- **Bug fix:** Fixed BrandSettings.vue image upload bug — file uploads stored file_url as string but API expected object, causing data loss on save
- **Highlight:** Real production LMS backend ownership — custom Frappe modules (quiz/homework/question bank), cross-service async transcription integration, Docker/CI-CD, production deployment with SSL

#### Frappe Docker Infrastructure
- **Stack:** Docker Compose, GitHub Actions, Traefik, Let's Encrypt, MariaDB, Redis
- **What it does:** Custom deployment automation for Frappe LMS using Frappe Docker official images
- **Includes:** Custom `easy-install.py` script for one-command deploy/upgrade/build cycle
- **System Design Documentation:** Produced comprehensive Arabic-language Frappe system design docs — architecture overview, data flow, request lifecycle, CI/CD pipeline guide

---

### AI / Transcription Projects

#### Transcription Faster-Whisper Service ⭐ (June 2026)
- **Repo:** https://github.com/AhmedMohamedomar74/transcription-faster-whisper-service
- **Context:** Built for the Simple Solutions part-time role (see kb-03-experience-other.md) — production
  companion service to Simple_Lms (auto-transcribes lesson audio/video)
- **Stack:** Python, FastAPI, faster-whisper (CTranslate2), Celery, Redis, MongoDB, SeaweedFS, Docker Compose, CPU int8 quantization
- **Date:** June 2026 (v2 late June — storage + streaming + CI/CD)
- **Type:** Microservice for async audio transcription using faster-whisper on CPU
- **What it does:** REST API that accepts audio files, runs transcription via faster-whisper in background Celery workers, stores results permanently in MongoDB, serves query/comparison endpoints
- **v2 (late June 2026):**
  - SeaweedFS S3-compatible object storage integration for media files
  - New upload and streaming endpoints
  - Inter-service integration with the Frappe LMS over a shared Docker network — LMS auto-sends lesson audio/video for transcription
  - CI/CD deploy pipeline: encoded .env transfer over SSH, stop-old-containers clean deploys, bucket-creation retries
- **Key features:**
  - Async transcription via FastAPI + Celery (non-blocking upload → poll for result)
  - Multi-model support — per-request `model_size` selection (tiny, base, small, medium); cached in memory across requests
  - Audio chunking — files longer than 10min are split into parallel Celery tasks
  - MongoDB persistence — stores transcription results permanently (job_id, segments, model, language, VAD stats, processing time)
  - Query endpoints: `GET /transcriptions` (filterable, paginated), `GET /transcriptions/stats` (aggregated metrics), `GET /transcriptions/compare` (side-by-side model comparison), `GET /transcriptions/{job_id}/segments`
  - CPU-optimized: int8 quantization, configurable cpu_threads/beam_size/batch_size
- **Highlight:** End-to-end transcription microservice from scratch — FastAPI async API, Celery background workers, MongoDB persistence, Docker Compose orchestration, CPU-friendly Whisper inference

---

#### Patient Management Service ⭐ (most recent — June 2026)
- **Repo:** https://github.com/AhmedMohamedomar74/patient-management-spring-boot-
- **Stack:** Java 17, Spring Boot 4.0.6, Spring Data JPA, Hibernate, PostgreSQL (prod), H2 (dev), Jakarta Bean Validation, Maven, Docker (multi-stage), Docker Compose
- **Date:** June 2026
- **What it does:** RESTful microservice for patient record management — full CRUD, UUID PKs, duplicate email guard, field-level validation errors, layered architecture (Controller → Service → Repository → DB) with DTOs and Mapper
- **Architecture:** GlobalExceptionHandler via @ControllerAdvice, Spring Profiles (dev = H2, prod = PostgreSQL via env vars), non-root Docker user for security
- **API:** GET/POST/PUT/DELETE `/patients` — returns proper HTTP status codes
- **Highlight:** Proper Spring Boot microservice with production-grade patterns: DTO separation, layered arch, dual DB profiles, Docker multi-stage build

#### Sprint-Boot Tutorial
- **Repo:** https://github.com/AhmedMohamedomar74/Sprint-Boot
- **Stack:** Java 26, Spring Boot 4.0.6, Spring Data JPA, PostgreSQL, Maven, Docker Compose
- **Date:** June 2026
- **Note:** Amigoscode tutorial project — foundational Spring Boot learning (REST, JPA, PostgreSQL)

---

*Note: in the source Base.md, the Patient Management Service and Sprint-Boot
Tutorial entries appear directly under the "AI / Transcription Projects"
heading (no separate Java/Spring Boot heading exists in the original) — that
grouping is preserved verbatim here even though the content is unrelated to
AI/transcription.

---

### Generative AI / LLM (Odoo) Projects — Private Business Product

#### Bilingual Odoo 18 LLM Maintenance Assistant (odoo-llm-local) ⭐ (Oct 2026 – present, under development)
- **Repo:** private business product — never link (the kb-06 §7 URL list is
  closed and this is not on it); never name any client
- **Status:** private business product under development (demo/prototype for
  client evaluation and engineer testing) — NEVER claim "production", "live
  traffic", or "serving customers" (same treatment as the AI voice call-center
  demo, per kb-07)
- **Stack:** Python, Odoo 18 addon framework (mail/chatter integration, SSE
  streaming), OpenAI-compatible LLM API subscription (Qwen3.7 Plus primary,
  MiniMax M3 transparent failover), LLM function/tool calling (3–5 read-only
  tools with JSON-schema contracts), pgvector (manuals RAG indexing),
  PostgreSQL 15, Pydantic, Docker Compose, Traefik v3 + Let's Encrypt TLS,
  Odoo test runner + pytest
- **What it does:** bilingual (English / Standard Arabic / Egyptian colloquial)
  maintenance-history Q&A assistant embedded in the Odoo chatter — a technician
  asks "what has been done to this asset?" in formal English, standard Arabic,
  Egyptian colloquial with informal machine names, or mixed sentences, and gets
  a dated, cited list of work orders; when data is absent it says so plainly
  instead of inventing a root cause
- **GenAI substance built:**
  - Bilingual system-prompt governance with explicit honesty rules ("I don't
    know" beats fabrication) and a held-out colloquial test corpus
  - 4-tier equipment resolution (exact → colloquial alias → fuzzy → partial)
    on a `x_colloquial_aliases` field, so informal names and typos resolve
  - Read-only tool-calling agent: `lookup_equipment`,
    `get_maintenance_history` (cited WO records), `get_attachment_content`
    (image/PDF, 10 MB cap), plus manuals lookup tools on a RAG index
  - Answer-format contract: every response carries a `body_json` sidecar
    (`format_version / language / direction / records / notes`) where
    `records[]` must cover every cited work-order id; violations surface in an
    admin "Known Bugs" view
  - Anti-hallucination validator: equipment-topic questions answered without a
    `lookup_equipment` tool call are flagged and logged
  - HTML-not-markdown + per-paragraph RTL/bidi render pipeline (Arabic-dominant
    blocks render RTL, Latin/numeric runs stay isolated in `<bdi>`, pipe and
    tab tables become bordered HTML tables)
  - Guards: daily per-user call cap, provider monthly-quota flag, tool-call
    short-circuit, attachment pre-flight validation, transparent model failover
  - Manuals panel: upload PDF/TXT/MD/DOCX/XLSX (≤50 MB) → chunk → embed via the
    provider → pgvector index, background worker indexing
- **Tests:** 14 test files (~1.7K LOC) — honesty guardrails, bilingual parity,
  provider swap, tool-call guards, isolation, per-user-story coverage
- **Ops:** one-command local setup and fresh-VM deploy scripts (Docker image
  with dependencies baked in, Traefik public edge + TLS, provider credential
  entered in the UI only — never in `.env`)
- **Highlight:** end-to-end GenAI agent inside a real business ERP —
  tool-calling + RAG + honesty guardrails + Arabic-dialect-first UX (Egyptian
  colloquial) + a validated answer-format contract with RTL/bidi rendering

Framing: user-confirmed Nov 2026 — private business product, currently under
development. Frame with "Building/Built" verbs; never link, never name a
client, never write "production/live/serving customers". For AI/ML JDs it is
the GenAI depth proof (tool-calling agent + RAG + guardrails inside a real ERP
context); for Odoo/ERP JDs it is the "AI inside business software" story.

See `kb-05b-projects-personal.md` for Backend, Embedded/IoT, and
Learning/Training projects. See `kb-06-urls-tailoring-guide.md` for which
projects to lead with per role type, and the projects pool table. See
`kb-07-rules-fixed-lines.md` for hard constraints on how these projects may
be described (freelance Kubernetes work = Experience, not Projects; NEVER name
the client/employer; both repos private and never linked; never claim
production/live without evidence).*

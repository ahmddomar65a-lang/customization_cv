<!-- Part of Ahmed's CV knowledge base (split for claude.ai Project uploads), sourced
verbatim from "Ahmed Mohamed Omar Base.md" (§3, non-TelNova blocks). Do not
edit Base.md from here.
Siblings: kb-01-identity-positioning.md, kb-02-experience-telnova.md,
kb-03-experience-other.md, kb-04-education-skills.md,
kb-05a-projects-production.md, kb-05b-projects-personal.md,
kb-06-urls-tailoring-guide.md, kb-07-rules-fixed-lines.md.
This file covers: Simple Solutions, the Freelance Kubernetes/DevOps contract, the
Freelance Backend Developer contract (Nov 2025 – Jan 2026), and OFI experience
entries (§3). See kb-02-experience-telnova.md for the TelNova entry. The
Kubernetes + NestJS freelance work details (stack + bullets) live in
kb-05a-projects-production.md for reference, but in every CV it is listed under
Experience as a freelance entry — NEVER under Projects, and NEVER with the
client/employer name in CV output. See kb-07-rules-fixed-lines.md for hard
constraints — notably: Simple Solutions must always be labeled "Part-time" and
its Frappe basis must never be named in CV output.

Current-role context (Oct 2026): Simple Solutions Part-time ran May 2026 – Sep
2026 (ended Sep 2026; now a past role). The freelance Backend & DevOps Engineer
contract (Sep 2026 – Present) is the sole current role. The freelance project is
framed as full-stack — Helm/Kubernetes cluster side, NestJS backend control
plane, and a Next.js (React full-stack framework) control-panel frontend
companion. Both freelance repos remain private and unlinked; the client/employer
name is never written in any CV output. -->

# Ahmed Mohamed Omar — Agent Knowledge Base (Part 3 of 8): Simple Solutions, Freelance, OFI

## 3. Professional Experience (continued) — Simple Solutions, Freelance Kubernetes, Freelance Backend, OFI

### Simple Solutions — Backend Developer (Part-time)
**Remote · May 2026 – September 2026** (started May 20, 2026; ended Sep 2026)

Part-time backend role building an EdTech LMS platform end to end. Ahmed's
scope was Backend; he drove the platform decision, owned CI/CD, and built
two supporting services. The role ended Sep 2026 alongside the close of the
TelNova full-time role — both are now past roles. The freelance Kubernetes
contract (Sep 2026 – Present, listed in the next entry) is the sole current
role.

#### Platform Decision — Frappe LMS
- Proposed adopting Frappe/Frappe LMS instead of building the platform from
  scratch — cut delivery time substantially by reusing a production-grade
  LMS core and focusing effort on custom features (architectural decision
  credit, not just implementation)

#### LMS Backend Features (fork of frappe/lms — Simple_Lms)
- Built the Quiz module: full CRUD for quizzes and questions, quiz updates
  with in-place question handling
- Built a Question Bank API: CRUD, file-upload question type, attachment
  upload/download endpoints on questions
- Built the Homework module: creation/validation, student submissions with
  grading, resubmission blocking, enforcement that all questions are answered,
  file-upload handling; Postman collections for the whole API surface
- Implemented private lesson-media handling: private media URL management,
  upload/serve resource endpoints, proper serialization of lesson content
- Auth & API hardening: Google OAuth with user profile in login response,
  phone-number authentication (signup/login), retry login, pagination across
  courses/mobile/quiz endpoints, enrollment/user-courses endpoints
- Arabic localization: .po translation files, removed hardcoded English
  strings across the UI

#### Transcription Microservice + LMS Integration
- Built the CPU-optimized faster-whisper transcription service (full details
  in kb-05a-projects-production.md) and integrated it with the LMS via
  **webhooks**: lesson audio/video uploads are auto-sent for transcription,
  and background **jobs run through Celery** workers — a real two-service
  async microservices pipeline (services talk over a shared Docker network)
- Added SeaweedFS S3-compatible object storage for media, upload and
  streaming endpoints

#### Meeting App MVP (LiveKit)
- Built an MVP video-meeting app with moderator capabilities using LiveKit
  (full details in kb-05a-projects-production.md, livekit-meeting): moderation
  panel, waiting room, invite links, recording pipeline

#### CI/CD & Deployment
- Owned CI/CD for the project: SSH-based GitHub Actions deploy workflow,
  secure env bootstrap (generated passwords, encoded .env transfer),
  first-deploy site creation logic, dynamic service recreation, custom
  Docker image builds pushed to GHCR, Traefik + Let's Encrypt production
  deployment (`dev.scolair.site`)

---

### Freelance Backend & DevOps Engineer (Kubernetes App-Hosting Platform)
**Remote · September 2026 – Present**

⚠️ CV-output rule (kb-07): list in Experience as a freelance entry with the
generic label `Freelance Backend & DevOps Engineer` (or similar freelance
label) — NEVER name the client/employer in any CV output. Both repos remain
private and unlinked. The technical content below is the detail an agent needs
to write bullets; it is NOT copy-pasted into CV output.

Freelance contract building a Kubernetes-based app-hosting platform that gives
each customer an isolated, ready-to-use business-app environment from a single
shared image. Full-stack delivery across three layers: (1) Helm/Kubernetes
cluster side, (2) NestJS backend control plane, and (3) a Next.js (React
full-stack framework) control-panel frontend companion — alongside custom Odoo
application code that ships inside the tenant image.

#### Odoo Tenant Factory — Kubernetes + Helm (cluster side)
- Multi-tenant Odoo 19 provisioning "factory" on Kubernetes: one Helm release
  per tenant in its own isolated namespace (Odoo + PostgreSQL 17 StatefulSets,
  PVCs, Secrets, ConfigMaps), single shared image reused by every tenant
- Two authored Helm charts: `odoo-tenant` (StatefulSets, rendered Secrets/
  ConfigMaps, PVCs, HTTPRoute) and `odoo-gateway` infra chart; values/
  templates/_helpers.tpl/NOTES.txt, per-tenant values
- Gateway API + Traefik gateway controller with cross-namespace HTTPRoutes,
  `/websocket` → 8072, per-tenant subdomain
- Custom Odoo Python addons: `setup_company` addon drives first-boot company
  profile + admin password from `company.json` via post_init_hook;
  `business_types.json` maps business type → module set (restaurant, hotel,
  retail, manufacturing, services); `entrypoint.sh` runs `odoo --init` on
  first boot, demo data off

#### NestJS Tenant Orchestrator — Backend Control Plane
- NestJS (TypeScript) REST API automating the full tenant lifecycle: create →
  ready → suspend/resume → delete; replaces manual helm operations
- Hybrid deploy: `helm template` then server-side apply via
  `@kubernetes/client-node` (fieldManager: tenant-controller), keeps one source
  of truth in Kubernetes
- Plan tiers (basic/standard/pro) auto-derive resources, storage, and worker
  counts; domain vs IP+port access modes; server-generated passwords shown
  once then masked in all subsequent responses
- Per-tenant BullMQ + Redis reconcile worker with retry/backoff; SSE stream of
  phase transitions; `{ data, meta }` envelope + cursor pagination
- Swagger/OpenAPI 3.1 docs, RFC 7807 error responses, JWT auth, 100+ automated
  tests; SQLite (dev) / K8s annotations (prod) state store

#### Next.js Control Panel — Frontend
- Next.js (React full-stack framework) companion UI for the NestJS
  orchestrator: admin login, tenant list + detail, create/resume/suspend/delete
  flows, live SSE-driven phase timeline, plan-tier selection, copyable one-time
  password reveal
- React 19, react-hook-form + Zod for client-side validation against the same
  contracts the backend exposes; consumes the NestJS `/api/v1/tenants*` surface
- Jest unit tests + Playwright e2e + axe accessibility scans; runs as a second
  container alongside the API in dev (`web` on port 3001, `orchestrator` on
  port 3000)

#### Operational notes
- This is the sole current role (Sep 2026 – Present); Simple Solutions Part-time
  ended Sep 2026 and TelNova ended Sep 2026 — both are past roles
- Both repos private; never attach GitHub links; never write any client/
  employer name in CV output
- Work is ongoing; use present-tense verbs (Building / Designing / Adding /
  Built). Never claim "production" / "live traffic" / "serving customers"
  without evidence

---

### Freelance Backend Developer
**Remote · November 2025 – January 2026**

- Built e-commerce REST API with Paymob payment gateway integration
- JWT authentication, Multer file uploads, Nodemailer notifications
- Optimized MongoDB schema design
- Implemented real-time Socket.IO features

---

### Freelance Embedded & IoT Developer
**Remote · January 2025 – February 2025**

- Built a Wi-Fi universal IR remote that auto-detects air-conditioner protocols, so one device controls different AC brands (ESP8266, IR protocols, C++)
- Integrated the remote with Home Assistant as a climate device over MQTT, enabling control from the dashboard (MQTT, Home Assistant)

---

### OFI — Operations Startup Leader
**Beni Suef · November 2024 – April 2025**

- Led cross-functional teams through production startup phases
- Delivered milestones under pressure via structured problem-solving
- Clear cross-team communication and ownership in ambiguous environments

---

*See `kb-02-experience-telnova.md` for the TelNova entry (Nov 2025 – Sep 2026,
Ahmed's most recent full-time role). The Freelance Kubernetes section above is
the freelance Experience entry (Sep 2026 – Present, the sole current role); the
underlying technical detail (Helm charts, NestJS control-plane architecture,
Next.js control-panel frontend) is mirrored in `kb-05a-projects-production.md`
for cross-reference. Both freelance repos are private and unlinked — never attach
a link, never name the client. See `kb-06-urls-tailoring-guide.md` for
ready-made paragraphs (Para SS-A through SS-F, Y-1/Y-2) built from this content.
See `kb-07-rules-fixed-lines.md` — critically, the rule that Simple Solutions
must always be labeled "Part-time" and dated May 2026 – Sep 2026 (a past role),
the rule never to write "Frappe" in Simple Solutions CV content, and the rule
never to name the freelance client in any CV output.*

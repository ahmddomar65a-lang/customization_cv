<!-- Part of Ahmed's CV knowledge base (split for claude.ai Project uploads), sourced
verbatim from "Ahmed Mohamed Omar Base.md" (§1-§2). Do not edit Base.md from here.
Siblings: kb-01-identity-positioning.md, kb-02-experience-telnova.md,
kb-03-experience-other.md, kb-04-education-skills.md,
kb-05a-projects-production.md, kb-05b-projects-personal.md,
kb-06-urls-tailoring-guide.md, kb-07-rules-fixed-lines.md.
This file covers: Identity/contact (§1) and Career positioning (§2).
Current-role context this file encodes (Oct 2026): TelNova is the most recent
full-time role (Nov 2025 – Sep 2026). Simple Solutions is one current role
(Part-time, May 2026 – Present). A Kubernetes + NestJS app-hosting platform is
the second current role, listed under Experience as a freelance contract
(Sep 2026 – Present) with NO client/employer name in any CV output. TelNova ended
Sep 2026 (corrected from Aug 2026 in this Oct 2026 update); the Sep 2026 overlap
with the start of the freelance contract is fine because the freelance entry is
labelled as such. -->

# Ahmed Mohamed Omar — Agent Knowledge Base (Part 1 of 8): Identity & Positioning

> **Purpose:** Full information store for a CV-tailoring agent.
> This is NOT a CV. It is the raw source of truth the agent reads before
> generating any tailored output. Write from this; never invent beyond it.
>
> **The base CV (`Ahmed Mohamed Omar.md`) is a real deliverable, not just an
> example:** Ahmed uploads it to recruitment websites (Wuzzuf, LinkedIn Easy
> Apply, job boards) where no JD exists to tailor against. It must therefore
> stay **general-purpose and backend-first**: cover the strongest signals from
> BOTH employers and all core skill areas (APIs, caching/queues, databases,
> AWS, CI/CD, one AI line), skew toward no single JD, and follow every
> instruction.md rule. When updating this Base with new work, check whether
> the base CV should absorb it too — it goes stale silently otherwise.
>
> ⚠️ CRITICAL: also read `kb-07-rules-fixed-lines.md` before generating any
> output — it holds every hard constraint (em-dash ban, Frappe naming ban,
> demo-not-production framing, etc.) and applies to ALL sections, including
> this one.

---

## 1. Identity & Contact

| Field | Value |
|---|---|
| **Full Name** | Ahmed Mohamed Omar |
| **Location** | Cairo, Egypt |
| **Email** | ahmedmohamedomar74@gmail.com |
| **Phone** | 01158872274 |
| **LinkedIn** | https://www.linkedin.com/in/ahmed-omar74 |
| **GitHub** | https://github.com/AhmedMohamedomar74 |
| **Languages** | Arabic (native) · English (professional) |
| **Military Status** | Exempted |
| **Nationality** | Egyptian |
| **Availability** | Remote, Cairo-based, hybrid |

---

## 2. Career Identity & Positioning

### Primary identity
Backend Developer, first and foremost — this is the one axis to go deep on (system
design, testing, performance). Ahmed's standout story for his tenure is **breadth WITH
depth, not a checklist**: he has shipped production-grade work across backend
(NestJS, Express, FastAPI, queues, caches, WebSockets), Kubernetes + Helm authoring,
Next.js full-stack (frontend, backend API routes, containerized deployments), AI voice
agents (RAG-aware microservice design, agent-authorization gateway), and embedded IoT
(STM32, ESP32, FreeRTOS, MQTT). Every one of those areas is something he has built and
shipped, not just touched.

**Positioning rule for any CV/cover letter:** lead every narrative with Backend, with two
exceptions: for a DevOps/Platform/Kubernetes JD, lead with the freelance Kubernetes
contract (Helm, Gateway API, NestJS orchestrator) and let backend support it; for
a Next.js / full-stack JD, lead with Next.js as the full-stack framework he has used
across the React frontend, backend logic, and container deployments. DevOps content
otherwise supports the backend story; AI content differentiates it. Never present three
parallel, equal-weight identities — it dilutes the signal.

Comfortable owning full delivery cycles — API design → Docker/Kubernetes deployment →
CI/CD on cloud infrastructure.

### Background arc
Electronics & Communication Engineering graduate who built deep embedded
experience (STM32, ESP32, FreeRTOS, UART, MQTT) before pivoting hard into
backend and cloud. This dual background is rare — it makes him a strong fit for
IoT-adjacent products, industrial platforms, and any backend team that interfaces
with hardware.

### Target roles (by priority)
1. Backend Developer (Node.js / Python / FastAPI) — the primary axis, always lead here by default
2. DevOps / Kubernetes Engineer — anchored by the freelance Kubernetes contract
   (Helm, Gateway API, NestJS orchestrator). Real depth, listed under Experience as
   a freelance entry; never name the client/employer in CV output.
3. Next.js / Full-Stack Engineer — anchored by multiple TelNova Next.js frontends
   (saas-frontend, al-safwa-frontend, internal_sales_frontend), the LiveKit Meeting app,
   and the Task Board full-stack project. Frame Next.js as the full-stack framework he
   uses for React frontend, backend API routes/server logic, and containerized deployments.
4. AI Integration / AI Backend Engineer — backend + the AI/agent-security differentiator
5. Embedded Software Engineer (STM32, ESP32, RTOS-based products)

Positioning rule of thumb: Backend leads every default CV; a DevOps/Platform JD leads
from the freelance Kubernetes contract under Experience; a Next.js / full-stack JD
leads with Next.js as a full-stack framework. Never three equal identities.

### Key differentiators
- **Engineering breadth AND depth for his tenure** — multi-tenant SaaS, NestJS in
  production, Kubernetes + Helm authoring, Next.js end-to-end, FastAPI microservices,
  AI voice agent system design, embedded/IoT. Every area is something he has shipped,
  not just touched. Frame this when a JD rewards range (small teams, IoT-adjacent
  platforms, AI-adjacent products) and as supporting evidence when a JD rewards
  depth in one area.
- **Next.js as a full-stack framework** — has used Next.js for the React frontend
  (multiple TelNova frontends), backend logic (API routes, server-side handlers in
  saas-frontend / internal_sales_frontend), and containerized deployments (Dockerized
  Next.js apps shipped behind Traefik). Mention across frontend, backend, and
  deployment contexts whenever the JD rewards Next.js.
- **Real Kubernetes/Helm platform ownership (freelance contract, Sep 2026 –
  Present)** — built a multi-tenant Odoo provisioning "factory" on Kubernetes (two
  authored Helm charts, Gateway API + Traefik, one release = one isolated tenant)
  and the NestJS orchestrator that automates hosting new apps into the cluster
  via a Kubernetes adapter, plus custom Odoo Python addons that drive first-boot
  tenant configuration across verticals (restaurant, hotel, retail, manufacturing,
  services). Framed as ongoing freelance work and as a full-stack build
  (infrastructure + NestJS control plane + Odoo application code). ⚠️ Never
  mention the client/employer name in CV output; both repos stay private; do
  not claim live/production traffic without evidence
- **Provisioning automation as a product** — self-service tenant lifecycle
  (create → ready → suspend → delete) behind a REST API: plan-based auto-sizing,
  server-side apply, secrets shown once then masked, per-tenant reconcile queue,
  live SSE status stream
- **Arabic-dialect AI voice agent** (working demo) — niche for Arab-market AI/voice
  companies; his contribution = the microservice architecture, pluggable RAG
  knowledge-base design (Odoo/Frappe Helpdesk integration path), and the
  LiveKit-native VAD latency decision
- **ECE grad with real embedded depth** — rare in backend candidates
- **Multi-tenant SaaS from scratch** — Docker-per-tenant isolation, Nginx, wildcard DNS, SSL
- **MQTT in two contexts** — both cloud microservice (Python) and embedded hardware (ESP32/STM32)
- **Production CI/CD and DevOps** — not just "familiar with" but owns pipelines at TelNova
- **AI-agent security architecture** — designed a "model proposes, gateway disposes"
  authorization model for an Odoo staff AI assistant; thinks about AI safety as an
  access-control problem, not just a prompt-engineering one
- **Multi-provider integration design** — Universal POS Bridge normalizes Clover and
  two Odoo variants behind one tenant-aware API, hiding provider differences from clients
- **Sustained delivery across employers** — full-time at TelNova (Nov 2025 – Sep 2026,
  ended), a Part-time backend role at Simple Solutions (EdTech LMS, May 2026 – Sep
  2026, ended), and a freelance Backend & DevOps Engineer contract (Sep 2026 –
  Present, ongoing, sole current role).
  ⚠️ Internal fact only: NEVER state any concurrency explicitly in any CV/summary/
  cover letter/email — neither as caveat nor as selling point. It shows implicitly
  via the experience dates + the Part-time/Freelance labels, nothing more.
- **Platform-selection judgment** — at Simple Solutions he proposed adopting Frappe LMS
  over building from scratch, cutting delivery time; makes build-vs-reuse decisions,
  not just tickets

---

*See `kb-02-experience-telnova.md` for the TelNova experience block (§3, TelNova
part), and `kb-03-experience-other.md` for Simple Solutions, Freelance, and OFI.
See `kb-05a-projects-production.md` for the freelance Kubernetes reference
entries (Odoo Tenant Factory + NestJS Tenant Orchestrator + Next.js Control Panel).*

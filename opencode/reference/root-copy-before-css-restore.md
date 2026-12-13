# Ahmed Mohamed Omar
**DevOps Engineer**<br>
Cairo, Egypt · ahmedmohamedomar74@gmail.com · 01158872274<br>
[LinkedIn](https://www.linkedin.com/in/ahmed-omar74) · [GitHub](https://github.com/AhmedMohamedomar74)

## Summary
DevOps Engineer who automates the infrastructure behind multi-tenant SaaS products, from Kubernetes platforms to AWS provisioning and CI/CD pipelines. Authored Helm charts and Gateway API routing for a Kubernetes app-hosting platform, and wrote the NestJS service that automates it. Cut deployment time by ~80% at TelNova.

## Skills
**DevOps & CI/CD:** CI/CD, GitHub Actions, GHCR, Docker, Git, Trivy, Nginx, Traefik, Linux<br>
**Kubernetes & Cloud:** Kubernetes, Helm, Gateway API, StatefulSets, PVCs, AWS EC2, AWS CloudFormation, AWS SDK, S3<br>
**Languages:** Shell/Bash, Python, TypeScript, JavaScript, C/C++, SQL, YAML<br>
**Backend & APIs:** NestJS, Node.js, Express.js, FastAPI, REST APIs, JWT<br>
**Databases:** PostgreSQL, MongoDB, MariaDB<br>
**Storage & Messaging:** Redis, BullMQ, Celery, MQTT, MinIO, SeaweedFS<br>
**Embedded & IoT:** STM32F103, ESP32, ESP8266, FreeRTOS, UART, cJSON<br>

## Experience
**Freelance** · *Backend & DevOps Engineer* | Remote · Sep 2026 – Present
- Designing a Kubernetes platform that gives each customer an isolated Odoo 19 environment from one shared image, using two self-authored Helm charts (Kubernetes, Helm, StatefulSets, PVCs).
- Configuring per-tenant subdomain routing with cross-namespace routes and WebSocket support through a Traefik gateway controller (Kubernetes Gateway API, Traefik, HTTPRoute).
- Building a NestJS service that automates the tenant lifecycle (create, suspend, resume, delete) by rendering Helm charts and applying them to the cluster (NestJS, @kubernetes/client-node, server-side apply).
- Adding per-tenant background workers with retries, live status streaming, and plan-based sizing, plus a Next.js control panel for tenant operations with 100+ automated API tests (BullMQ, Redis, SSE, Next.js, OpenAPI).

**TelNova Solutions** · *Software Engineer* | Remote · Nov 2025 – Sep 2026
- Cut deployment time by ~80% and removed manual releases with an automated build, push, provision, and deploy pipeline (GitHub Actions, CI/CD, private Docker registry).
- Built image-based CI/CD for an Odoo 18 platform with linting, registry push, zero-touch deploys, rotating backups, and health checks (GitHub Actions, pg_dump, Docker).
- Designed multi-tenant hosting with one Docker container per tenant, subdomain routing, wildcard DNS, and automated SSL on Linux servers (Docker, Nginx, Linux VPS).
- Built a self-service backend that automatically provisions a dedicated cloud server per client from templates (AWS EC2, CloudFormation, AWS SDK, S3, TypeScript).
- Built a platform that installs business software onto client servers in 8 tracked steps, with retries and resume (NestJS, BullMQ, SSH, Docker Compose, Traefik).
- Added Trivy image security scanning to CI and shipped a white-label point-of-sale product with Traefik deployment (Trivy, GitHub Actions, Docker).
- Built an Arabic AI voice call center demo on a Contabo VPS; cut call delay using LiveKit's built-in voice activity detection (FastAPI, LiveKit, Docker, Nginx).

<div class="page"></div>

**Simple Solutions** · *Backend Developer (Part-time)* | Remote · May 2026 – Sep 2026
- Owned CI/CD for an EdTech platform: automated SSH deploys with secure secret setup and custom Docker images pushed to a registry (GitHub Actions, GHCR, Docker Compose).
- Deployed the platform behind a reverse proxy with automatic HTTPS certificates and clean redeploys (Traefik, Let's Encrypt, Linux).
- Built a background service that converts lesson audio and video to text, with S3-compatible storage and automated deployment (FastAPI, Celery, Redis, SeaweedFS, Docker Compose).
- Built quiz and homework APIs with grading and protection against invalid or repeated submissions (Python, REST APIs, MariaDB).

**Freelance** · *Backend Developer* | Remote · Nov 2025 – Jan 2026
- Built an e-commerce REST API with Paymob payment integration, secure JWT login, file uploads, and email notifications (Node.js, Express, Multer, Nodemailer).
- Optimized the database design and added real-time features (MongoDB, Socket.IO).

**Freelance** · *Embedded & IoT Developer* | Remote · Jan 2025 – Feb 2025
- Built a Wi-Fi universal infrared (IR) remote that auto-detects air-conditioner protocols, so one device controls different AC brands (ESP8266, C++, IR protocols) · [project post](https://lnkd.in/p/e9ed6zgv)
- Connected the remote to Home Assistant (open-source home-automation dashboard) as a climate device over MQTT (lightweight device messaging protocol), so the AC is controlled from the dashboard.

**OFI** · *Operations Startup Leader* | Beni Suef · Nov 2024 – Apr 2025
- Led teams in high-pressure production startup using structured problem-solving.

## Projects
**LiveKit Meeting**<br>
Stack: TypeScript, Next.js 15, LiveKit, Redis, MinIO, Docker Compose, Datadog
- Built a video-meeting app run as a multi-container Docker Compose setup, with cloud recording to S3-compatible storage, waiting room, moderator controls, and browser monitoring.

**Transcription Faster-Whisper Service** · [GitHub](https://github.com/AhmedMohamedomar74/transcription-faster-whisper-service)<br>
Stack: Python, FastAPI, faster-whisper, Celery, Redis, MongoDB, SeaweedFS, Docker Compose
- Built a service that turns uploaded audio into text in the background, with automated SSH deploys, clean container redeploys, and storage retries.

## Education
**Helwan University** · *B.Sc. ECE* | 2019–2024<br>
Graduation Project: Traffic Control using Deep Reinforcement Learning · [GitHub](https://github.com/AhmedMohamedomar74/adaptive-traffic-light-control-system)<br>
**ITI** · MEARN Stack Intern | Beni Suef | Jul–Nov 2024 · Graduation Project: [Eshare-Books](https://github.com/AhmedMohamedomar74/Eshare-Books)

## Additional
Arabic, English | Military: Exempted | Interests: AI, DevOps, SaaS

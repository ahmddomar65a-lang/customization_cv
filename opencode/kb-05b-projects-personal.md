<!-- Part of Ahmed's CV knowledge base (split for claude.ai Project uploads), sourced
verbatim from "Ahmed Mohamed Omar Base.md" (§6, remaining project categories).
Do not edit Base.md from here.
Siblings: kb-01-identity-positioning.md, kb-02-experience-telnova.md,
kb-03-experience-other.md, kb-04-education-skills.md,
kb-05a-projects-production.md, kb-05b-projects-personal.md,
kb-06-urls-tailoring-guide.md, kb-07-rules-fixed-lines.md.
This file covers §6 project categories: Backend Projects, Embedded & IoT
Projects, and Learning & Training Projects. See kb-05a-projects-production.md
for Production (TelNova), Full-Stack, Frappe LMS, and AI/Transcription
project categories. See kb-07-rules-fixed-lines.md for hard constraints on
CV output (e.g. never invent skills/tools not listed anywhere in this base). -->

# Ahmed Mohamed Omar — Agent Knowledge Base (Part 5b of 8): Projects — Backend, Embedded, Learning

## 6. Projects — Full Details (Part 2 of 2)

### Backend Projects

#### Call Campaign Simulator
- **Repo:** https://github.com/AhmedMohamedomar74/ollimiTask
- **Stack:** TypeScript, Node.js, Luxon
- **Date:** April 2026 (most recent project)
- **What it does:** Concurrent outbound call campaign engine — timezone-aware
  scheduling windows (startTime/endTime), configurable max concurrent calls,
  daily-minute caps, retry-with-delay logic, pause/resume/getStatus API
- **Architecture:** Clean `Campaign` / `IClock` interface separation for full
  testability; `RealClock` for production, injectable mock for tests
- **Highlight:** Shows TypeScript OOP design, concurrent async management,
  timezone handling (Luxon), production-quality code structure

#### E-Share Book Platform
- **Repo:** https://github.com/AhmedMohamedomar74/Eshare-Books
- **Stack:** Node.js, Express, MongoDB, Mongoose, Socket.IO, JWT, bcryptjs, Google OAuth (google-auth-library), Nodemailer, crypto-js + Frontend (HTML/CSS/JS)
- **Type:** Full-stack (Backend + frontend-user)
- **What it does:** Real-time collaborative book sharing — live Socket.IO updates,
  JWT + Google OAuth authentication, Nodemailer email notifications, full CRUD on MongoDB
- **Highlight:** Full-stack, Google OAuth, real-time, email notifications

#### E-Commerce REST API
- **Repo:** https://github.com/AhmedMohamedomar74/ITI-NodeJS-Ecommerce
- **Stack:** Node.js, Express, MongoDB, Mongoose, JWT, Multer, Nodemailer, Paymob
- **What it does:** Production-ready e-commerce backend — payment integration,
  file uploads, email notifications, JWT auth
- **Highlight:** Payment gateway (Paymob), full production feature set

#### Saraha Anonymous Messaging App
- **Repo:** https://github.com/AhmedMohamedomar74/Saraha-App
- **Stack:** Node.js, Express, MongoDB, Mongoose, JWT, bcryptjs
- **Date:** August 2025
- **What it does:** Anonymous message delivery API — users register, others send
  anonymous messages; JWT auth, bcrypt password hashing, modular MVC structure
- **Highlight:** Auth flow, anonymous delivery pattern

#### Blog API
- **Repo:** https://github.com/AhmedMohamedomar74/Blog-API-Project
- **Stack:** Node.js, Express, PostgreSQL, Sequelize ORM
- **What it does:** RESTful blog backend — relational schemas, user management,
  posts/comments, standardized error handling
- **Highlight:** PostgreSQL + Sequelize, relational data modeling

#### Demo (Node.js app skeleton)
- **Repo:** https://github.com/AhmedMohamedomar74/Demo
- **Stack:** Node.js, Express 5, Socket.IO, MongoDB, Mongoose
- **What it does:** Structured Express + Socket.IO + MongoDB app (likely a
  demo/template or interview task)
- **Note:** Similar structure to Saraha-App; demonstrates Socket.IO + MongoDB setup

---

### Embedded & IoT Projects

#### STM32 JSON Node System
- **Repo:** https://github.com/AhmedMohamedomar74/STM32-JSON-Nodes
- **Stack:** C, STM32F103C8, FreeRTOS, cJSON, UART, STM32CubeMX, Proteus
- **Date:** December 2024 – February 2025
- **What it does:** Embedded IoT system — JSON commands over UART control
  sensor/actuator nodes; LM35 temperature sensor, LDR light sensor, relay
  actuator; FreeRTOS manages tasks; Proteus simulation included
- **Commands:** `ENA`, `DIS`, `ACT`, `STA`, `DUR` verbs per node ID
- **Highlight:** FreeRTOS + JSON protocol + hardware simulation; full system demo

#### HomeAssistant IoT System
- **Repo:** https://github.com/AhmedMohamedomar74/HomeAssistant
- **Stack:** C++ (Arduino framework), ESP32, MQTT, Mosquitto, Home Assistant
- **Date:** November 2024
- **What it does:** Real-time home monitoring/control — ESP32 publishes temperature
  to MQTT topic, subscribes to LED control commands; Home Assistant dashboard
  shows gauge and toggle; custom MQTT firmware (no ESPHome)
- **Highlight:** Full MQTT pub/sub cycle, custom firmware, dashboard integration

#### FreeRTOS on ATmega32
- **Repo:** https://github.com/AhmedMohamedomar74/FreeRtos_Application_Atmega32
- **Stack:** C, ATmega32, FreeRTOS
- **Date:** October – December 2024
- **What it does:** FreeRTOS application ported and running on ATmega32
- **Note:** Shows RTOS knowledge on Atmel architecture

#### FreeRTOS on ATmega32 (earlier version)
- **Repo:** https://github.com/AhmedMohamedomar74/FreeRTOS-on-ATmega32
- **Stack:** C, ATmega32, FreeRTOS
- **Date:** March 2024

#### Solar Panel Tracking System
- **Repo:** https://github.com/AhmedMohamedomar74/Solar-panel-tracking
- **Stack:** Python
- **Date:** April – May 2024
- **What it does:** Solar panel orientation tracking system

#### Wave Generator
- **Repo:** https://github.com/AhmedMohamedomar74/Wave-Generator
- **Stack:** C
- **Date:** April 2024
- **What it does:** Signal/waveform generation in embedded C

#### SmartHome Project
- **Repo:** https://github.com/AhmedMohamedomar74/SmartHome_Project
- **Stack:** C++
- **Date:** June 2023
- **What it does:** Early smart home embedded project

#### IOT Freelance Work
- **Repo:** https://github.com/AhmedMohamedomar74/IOT_FreeLanceError
- **Stack:** C, ESP32/Arduino-style (Conf.h, logger_macro)
- **Date:** May 2025
- **What it does:** IoT freelance debugging/error-logging helper with macro-based
  logger for embedded devices

#### ATmega32 UART Bootloader
- **Repo:** https://github.com/AhmedMohamedomar74/Atmega32_Bootloader_with_UART
- **Stack:** C, ATmega32, UART, UDS (ISO 14229), Python, CRC
- **What it does:** Implemented and tested a bootloader that updates firmware over UART using UDS commands, page-by-page flash writing, response checks at every step, and a CRC check before launching the new program.
- **Highlight:** UDS-compliant (ISO 14229) UART bootloader with integrity checks

#### Wi-Fi IR Remote with MQTT & Home Assistant
- **LinkedIn post:** https://lnkd.in/p/e9ed6zgv
- **Stack:** C++, ESP8266, MQTT, Home Assistant, IR protocols
- **Date:** Jan 2025 – Feb 2025 (also listed as Freelance Embedded & IoT Developer experience)
- **What it does:** Built a Wi-Fi universal IR remote that auto-detects air-conditioner protocols so one device controls different AC brands; integrated with Home Assistant as a climate device over MQTT for dashboard control.
- **Highlight:** Protocol auto-detection + full Home Assistant / MQTT integration

#### Software Debugger
- **Repo:** https://github.com/AhmedMohamedomar74/Software-Debugger
- **Stack:** C
- **Date:** March 2024

#### ITI Graduation Project (Embedded)
- **Repo:** https://github.com/AhmedMohamedomar74/ITI-graduation-project
- **Stack:** C
- **Date:** September 2023

---

### Learning & Training Projects

#### NestJS Lab
- **Repo:** https://github.com/AhmedMohamedomar74/nest-lab1
- **Stack:** TypeScript, NestJS
- **Date:** October 2025
- **Note:** NestJS fundamentals — decorators, modules, controllers, providers

#### Embedded Linux Tasks
- **Repo:** https://github.com/AhmedMohamedomar74/Embedded-Linux
- **Stack:** Shell scripting, Linux
- **Date:** August 2024
- **Note:** All tasks from Embedded Linux diploma under supervision of Hazem Khaled

#### ITI E-Commerce Frontend
- **Repo:** https://github.com/AhmedMohamedomar74/ITI-E-Commerce-js
- **Stack:** JavaScript (vanilla)
- **Date:** July – August 2025
- **Note:** Frontend JS e-commerce project from ITI curriculum

#### Movie App
- **Repo:** https://github.com/AhmedMohamedomar74/Movie-App
- **Stack:** JavaScript
- **Date:** September 2025
- **Note:** Frontend movie browser app

#### Snake Game
- **Repo:** https://github.com/AhmedMohamedomar74/Snake_Game
- **Stack:** C
- **Date:** November 2024
- **Note:** Terminal-based snake game — C fundamentals

#### Portfolio Website
- **Repo:** https://github.com/AhmedMohamedomar74/portfolio
- **Stack:** JavaScript
- **Date:** September 2025

---

*See `kb-05a-projects-production.md` for Production (TelNova), Full-Stack,
Frappe LMS, and AI/Transcription projects. See
`kb-06-urls-tailoring-guide.md` for the full canonical list of GitHub URLs
(§7) and guidance on which projects to lead with per role type. See
`kb-07-rules-fixed-lines.md` for hard constraints, notably: never invent
skills/tools/experience not listed anywhere in this knowledge base.*

<div align="center">

```text
███╗   ██╗ ██████╗ ██╗   ██╗███████╗ ██████╗ ███╗   ██╗
████╗  ██║██╔═══██╗██║   ██║╚══███╔╝██╔═══██╗████╗  ██║
██╔██╗ ██║██║   ██║██║   ██║  ███╔╝ ██║   ██║██╔██╗ ██║
██║╚██╗██║██║   ██║╚██╗ ██╔╝ ███╔╝  ██║   ██║██║╚██╗██║
██║ ╚████║╚██████╔╝ ╚████╔╝ ███████╗╚██████╔╝██║ ╚████║
╚═╝  ╚═══╝ ╚═════╝   ╚═══╝  ╚══════╝ ╚═════╝ ╚═╝  ╚═══╝
```

**Digital Publishing, Media & Creative Systems Platform**

[![Live](https://img.shields.io/badge/Live-novzon.net-3b82f6?style=for-the-badge)](https://novzon.net)
[![Python](https://img.shields.io/badge/Python-3.13-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Django](https://img.shields.io/badge/Django-6.0.1-092E20?style=for-the-badge&logo=django&logoColor=white)](https://www.djangoproject.com/)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![Svelte](https://img.shields.io/badge/Svelte-5-FF3E00?style=for-the-badge&logo=svelte&logoColor=white)](https://svelte.dev/)
[![Astro](https://img.shields.io/badge/Astro-5-BC52EE?style=for-the-badge&logo=astro&logoColor=white)](https://astro.build/)
[![Flutter](https://img.shields.io/badge/Flutter-Dart-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Async](https://img.shields.io/badge/Async-Celery%20%2B%20Redis-CC0000?style=for-the-badge&logo=redis&logoColor=white)](https://redis.io/)
[![Testing](https://img.shields.io/badge/Testing-Playwright-2EAD33?style=for-the-badge&logo=playwright&logoColor=white)](https://playwright.dev/)

> **Showroom repository.** NovZon's production source code is private. This repository presents a sanitized technical overview of the platform, selected architecture decisions, subsystem case studies, and engineering evidence without exposing production credentials, private business logic, security-sensitive implementation details, or proprietary AI workflows.

</div>

---

## 📌 What Is NovZon?

**NovZon** is an independently developed digital publishing and media platform built around a shared Django backend and a collection of purpose-specific web, real-time, AI-assisted, and mobile interfaces.

The platform started as a web novel reader and gradually expanded into several connected product surfaces: structured document localization, writer tooling, anime tracking, webtoon/manga reading, real-time community features, synchronous reading rooms, audio and podcast workflows, Discord integration, gamification, and a native Flutter client.

Rather than forcing every interface into the same frontend model, NovZon uses different rendering and interaction strategies based on the needs of each surface. Public reading pages remain server-rendered where appropriate, while richer tools use React, Svelte, Astro, WebSockets, and mobile APIs.

### Engineering focus

- **Domain-oriented backend design** across multiple Django applications
- **Asynchronous processing** with Celery and Redis
- **Hybrid frontend architecture** using SSR, HTMX, React, Svelte, and Astro
- **Real-time communication** through Django Channels and WebSockets
- **Structured AI workflows** with explicit validation and review stages
- **Application security and release checks** using dedicated DevSecOps tooling
- **Architecture-as-Code** with LikeC4
- **Automated browser acceptance testing** across multiple product surfaces

---

## 🏗️ High-Level System Architecture

```mermaid
flowchart TB
    subgraph Clients["Client Applications & Frontends"]
        CoreUI["Core Reader & Catalog\nDjango + HTMX"]
        StudioSPA["Originals Studio\nReact + TypeScript"]
        NexaSPA["NEXA Community\nSvelte"]
        AnizonSPA["AniZon\nAstro + Svelte"]
        VoiceSPA["NovZon VOICE\nSvelte"]
        MobileApp["Native Mobile Client\nFlutter"]
        DiscordClient["Discord Community\nZonış"]
    end

    subgraph Edge["Edge, Routing & Identity"]
        ReverseProxy["Reverse Proxy / Edge"]
        Auth["Session Auth / JWT / OAuth2"]
    end

    subgraph Backend["Django Application Layer"]
        Reader["Publishing & Reader Services"]
        Studio["Writer / Worldbuilding Services"]
        Media["Anime, Comics & Media Services"]
        Community["Community & Reading Rooms"]
        Gamification["Academy, XP & Virtual Economy"]
        MobileAPI["Mobile REST API"]
        Security["Security Middleware & Sentinel"]
    end

    subgraph Async["Asynchronous & Event Processing"]
        Celery["Celery Workers"]
        Translation["Document Localization"]
        Audio["Audio / Podcast Processing"]
        Events["Transactional Outbox Events"]
        Automation["Operational & Integration Jobs"]
    end

    subgraph Data["Persistence & Runtime Infrastructure"]
        PostgreSQL[("PostgreSQL")]
        Redis[("Redis")]
        MediaStore[("Media / Static Assets")]
    end

    Clients --> Edge
    Edge --> Backend
    Backend --> Data
    Backend --> Async
    Async --> Data
```

This diagram intentionally stays at the system-boundary level. Internal network topology, private service contracts, AI prompts, scoring rules, and security-sensitive paths are not mirrored in the showroom.

---

## 🧩 Selected Subsystems

### 1. 📖 Core Publishing & Reading Platform

The original NovZon surface is a Django-based publishing and reading system for serialized long-form content.

- **Server-rendered reading experience:** Django templates and HTMX are used for the core reader and catalog where server rendering, indexability, and low client-side overhead are useful.
- **Reader customization:** Typography controls, Bionic Reading mode, reading progression, bookmarks, and account-linked preferences.
- **Background ingestion:** Celery workers handle document import, chapter processing, notification work, and other long-running jobs outside the HTTP request lifecycle.
- **Shared identity layer:** Reader activity connects with profiles, gamification, notifications, community features, and other NovZon product surfaces.

---

### 2. 🖋️ Originals Studio — Narrative Design & Worldbuilding Workspace

**Originals Studio** is a React-based workspace for writers to organize story information separately from the public reading interface.

Its main tools include:

| Workspace | Purpose |
|---|---|
| **Character Archive** | Character profiles, traits, and relationship data |
| **Snowflake Engine** | Progressive story planning from short premise to larger outline |
| **Plot Timeline** | Visual story-event mapping |
| **Emotion Matrix** | Tracking emotional direction across narrative sections |
| **Magic System Builder** | Rules, limits, abilities, and world-system constraints |
| **World Atlas** | Location and worldbuilding references |

The Studio also includes a TipTap-based editor and structured project context that can be assembled for AI-assisted writing workflows. The goal is to keep underlying story information explicit and editable rather than relying on a language model to remember the fictional world on its own.

---

### 3. 🌐 Renaissance — Document Localization & Review Pipeline

The **Renaissance** translation subsystem processes structured documents such as EPUB, Markdown, TXT, and HTML through a segment-oriented workflow.

Key engineering areas include:

- **Structured import and segmentation:** Documents are normalized into independently tracked segments before translation.
- **Provider and key allocation:** API usage is coordinated through an account-scoped provider/key allocation layer with rate-limit handling.
- **Validation before success state:** Structural and language-oriented checks are applied before generated output is written as a successful translation result.
- **Malformed-response recovery:** Fallback parsing attempts to recover usable body text from responses that fail the expected structured format.
- **Translation Memory:** Segment-level translated material can be reused to improve consistency across related content.
- **Review Studio:** Internal tooling provides run status, segment inspection, and pause/resume/cancel/reconciliation controls.
- **Protected legacy kernels:** Selected legacy translation kernels are retained as frozen reference implementations and checked using stored hashes.

The current repository documentation records **213+ mock-provider tests** for this subsystem, allowing validation without spending live API quota.

---

### 4. 🎙️ NovZon VOICE & Podcast Workflows

NovZon's audio tooling combines streaming, generated audio workflows, and a dedicated Svelte player surface.

- **Audio streaming:** Range-request support enables seeking within larger audio files.
- **Persistent playback state:** Playback progress can be associated with user state.
- **Podcast generation workflow:** Novel chapters can be converted into intermediate podcast-generation runs using prompt templates and source snapshots.
- **Background processing:** Long-running generation and media-processing work is delegated to asynchronous jobs.
- **Media validation:** File type, duration, access boundaries, and unavailable-media states are checked before playback.

The public VOICE surface is feature-gated while the underlying subsystem remains staged inside the platform.

---

### 5. 📺 AniZon — Anime Tracking Surface

**AniZon** is an anime catalog and tracking product that shares NovZon's identity, community, and gamification layers.

It includes:

- catalog and seasonal schedule browsing
- per-user watchlists and watch status
- episode and series ratings
- comments and activity
- release notifications
- REST endpoints consumed by an Astro/Svelte frontend

Rather than operating as a standalone account system, AniZon reuses the wider NovZon user and progression infrastructure.

---

### 6. 💬 NEXA — Real-Time Community Hub

**NEXA** provides structured discussion features around novels, media, and community activity.

- Django Channels and Redis-backed WebSocket communication
- nested replies and voting
- media uploads with sanitization
- real-time typing/presence features
- signal-driven notifications
- atomic database operations for concurrency-sensitive actions

The repository also contains browser acceptance coverage for desktop and mobile NEXA routes alongside backend tests.

---

### 7. 🌌 Zonış — Discord Community & Operations Integration

**Zonış** connects NovZon accounts and platform events with the Discord community.

Key components include:

- **OAuth2 account linking:** One-to-one NovZon ↔ Discord account association
- **Discord Linked Roles:** Selected platform metadata can be reflected in Discord role state
- **Transactional outbox:** Platform events are written to PostgreSQL and later delivered by Celery workers
- **Community tools:** Ranking, reputation, reminders, suggestions, tickets, and other Discord-native interactions
- **Grounded assistant tooling:** AI-assisted responses can query active NovZon data rather than relying only on model memory
- **Administrative confirmation flows:** Higher-impact operations can require explicit confirmation before execution

The outbox architecture is used to separate database transactions from external delivery work rather than making Discord API calls directly inside the original web request.

---

### 8. 🎨 ComiZon — Webtoon, Manga & Manhwa Reader

**ComiZon** is NovZon's image-based reading subsystem for webtoons, manhwa, manga, and manhua.

Supported presentation modes include:

- **Flow:** continuous vertical reading
- **Cinematic:** full-screen image-focused transitions
- **Classic:** conventional page-oriented reading

The subsystem includes its own content models, page sequencing, reading history, image-delivery logic, and ingestion tasks.

> Experimental multimodal OCR, visual-text processing, restoration, and automated typesetting work is developed as a related engineering project rather than being presented here as part of the core ComiZon reader contract.

---

### 9. 👥 Reading Rooms — Synchronous Social Reading

Reading Rooms explore real-time shared reading through WebSocket-based room state.

- room and participant lifecycle management
- synchronized reading-position controls
- live participant presence
- room chat
- multi-user WebSocket integration tests

This subsystem is designed around small event payloads and explicit shared-room state rather than repeatedly refreshing the reader page.

---

### 10. 📱 Native Flutter Client

NovZon also includes a native Flutter client backed by a dedicated mobile REST surface.

The mobile architecture covers multiple NovZon domains through JWT-authenticated endpoints and feature-specific modules for areas such as the reader, catalog, library, AniZon, NEXA, notifications, profile, and gamification.

The mobile application remains under active development and is not presented as a released app-store product.

---

### 11. ⚡ Academy, Gamification & Virtual Economy

Several cross-platform modules provide progression and engagement features:

- XP, levels, badges, and reading streaks
- a virtual currency wallet and transaction history
- signal-driven rewards from reading, community, and Academy activity
- structured Academy skills, missions, prerequisites, and AI-assisted writing evaluation
- marketplace-oriented APIs and scheduled economy tasks

Concurrency-sensitive balance updates use transactional database operations rather than relying on client-side state.

---

### 12. 🛡️ Sentinel & Application Security

NovZon includes both application-level security controls and an internal automated security-check workflow.

**Sentinel** is the platform's behavioral telemetry layer for content-access analysis. Its documented design includes:

- content-request classification
- HMAC-based pseudonymous actor identifiers rather than raw IP storage in telemetry
- request timing and regularity analysis
- isolated Redis storage for security telemetry
- trusted edge / proxy identity handling

Separate DevSecOps checks use:

- **Semgrep** for static analysis
- **Trivy** for dependency, configuration, and container-oriented scanning
- **Gitleaks** for secret detection
- **pip-audit** for Python dependency advisories

These tools are treated as automated detection and release-review inputs; their use is not presented as a guarantee that the application is vulnerability-free.

---

## 🛠️ Selected Engineering Problems

### 1. Recoverable State in Long-Running Background Jobs

Long document-processing workflows may span many segments and external API calls. If work is interrupted, progress needs to remain reviewable and resumable rather than forcing the entire document to restart.

In affected workflows, state updates are written explicitly and refreshed around critical checkpoint operations so persistence does not depend on ambiguous in-memory mutation behavior.

```python
task.refresh_from_db()

updated_chunks = dict(task.chunks)
updated_chunks[chunk_id] = result

task.chunks = updated_chunks
task.save(update_fields=["chunks", "updated_at"])
```

This pattern is one part of a larger state-management approach that also uses per-segment status and recovery logic in newer processing pipelines.

---

### 2. Hybrid Frontends Instead of a Single Universal SPA

NovZon deliberately uses different frontend approaches for different interaction patterns.

- **Django + HTMX:** public reader and server-rendered content surfaces
- **React:** state-heavy creative tooling and visual editing
- **Svelte:** interactive community and media interfaces
- **Astro + Svelte:** AniZon shell and selectively hydrated interactions
- **Flutter:** native mobile client

The objective is not to maximize the number of frameworks, but to keep each product surface close to the rendering and state model it actually needs.

---

### 3. Rate-Limit-Aware Translation Workflows

Long translation runs must operate within provider quotas while remaining recoverable after cooldowns or interrupted tasks.

The translation layer therefore tracks provider/account availability separately from individual document jobs. Workers can pause affected work, preserve segment state, and continue after an eligible key or quota window becomes available.

---

### 4. Transactional Events Across External Systems

Platform events such as level changes, badges, or chapter publications may need to trigger Discord or other external actions.

Instead of performing those network calls inside the original database transaction, event records are written to a PostgreSQL outbox and processed asynchronously by Celery workers. This keeps application state changes and external delivery concerns separate.

---

### 5. Structured AI Output Is Treated as Untrusted Input

LLM output is not assumed to match the requested schema simply because a prompt requested JSON or another structured format.

Translation and AI-assisted workflows therefore include parsing, validation, error classification, retry limits, and review states. When a response is malformed but contains recoverable body text, fallback parsing can preserve the usable portion without marking unchecked output as successful by default.

---

## 🧪 Engineering Evidence

Because the production repository is private, this showroom relies on **sanitized, reproducible engineering evidence** rather than publishing source code.

### Current automated evidence recorded in the project

| Area | Evidence |
|---|---|
| **Renaissance translation** | 213+ mock-provider tests documented in the current system snapshot |
| **Originals Studio** | Browser acceptance coverage across Studio and public routes, backed by Django tests |
| **NEXA** | Backend tests plus desktop/mobile browser acceptance coverage |
| **AniZon** | Browser acceptance coverage across desktop and mobile routes |
| **VOICE** | Dedicated browser acceptance workflow for the media surface |
| **Security** | Semgrep, Trivy, Gitleaks, and pip-audit integrated into security review scripts |
| **Architecture** | LikeC4 definitions plus automated architecture validation |
| **Deployment** | Preflight, static-integrity, health-check, and backup scripts documented in the private repository |

The counts above are intentionally treated as **point-in-time repository evidence**, not permanent quality guarantees.

<!--
Future evidence snapshots should be generated from a specific commit and include:
- commit SHA and test date
- total unit/integration/browser test counts
- pass/fail/skipped summary
- backend coverage
- Lighthouse median across repeated runs
- k6 API p50/p95/p99 + error rate under a documented workload
- WebSocket synchronization benchmark
- sanitized Semgrep/Trivy/Gitleaks/pip-audit summary
- Renaissance corpus benchmark (acceptance, retry, salvage, interruption recovery)
-->

---

## 🧰 Technology Map

| Layer | Technologies | Main Role |
|---|---|---|
| **Backend** | Python 3.13, Django 6.0.1, Django REST Framework | Domain logic, ORM, APIs, permissions |
| **Async processing** | Celery, Redis | Background jobs, document pipelines, notifications, event delivery |
| **Database** | PostgreSQL 16 | Primary persistent application data |
| **Real-time** | Django Channels, WebSockets, Redis | NEXA, reading rooms, presence/event delivery |
| **Core reader** | Django Templates, HTMX | Server-rendered reading and catalog surfaces |
| **Writer tooling** | React 19, TypeScript, Vite, TipTap | Originals Studio |
| **Community UI** | Svelte 5, TypeScript | NEXA and interactive surfaces |
| **Anime frontend** | Astro 5, Svelte 5 | AniZon |
| **Audio UI** | Svelte, browser audio APIs | VOICE and podcast playback |
| **Mobile** | Flutter, Dart | Native client |
| **Media processing** | FFmpeg | Audio/media processing workflows |
| **Browser automation / QA** | Playwright | Acceptance and browser-level validation |
| **Security tooling** | Semgrep, Trivy, Gitleaks, pip-audit | Automated security review inputs |
| **Architecture** | LikeC4, C4 model | Version-controlled system modeling |

---

## 🏛️ Architecture-as-Code

The platform's system boundaries and relationships are modeled with **LikeC4** inside the private production repository.

The model covers application domains, containers, background processing relationships, and selected external integrations. Validation scripts are used during local preflight checks to detect invalid or undefined architecture relationships.

```bash
npm run architecture:validate
```

The showroom intentionally exposes only high-level views rather than the complete internal model.

---

## 🔒 Public / Private Boundary

This repository does **not** contain:

- production source code
- API keys, credentials, or deployment secrets
- private infrastructure hostnames or network topology
- internal AI system prompts or agent instruction chains
- recommendation, ranking, or gamification scoring formulas
- security-sensitive bypass logic
- private operational automation
- user data or production content examples

The purpose of the showroom is to make the **scope, architecture, and engineering approach** of NovZon inspectable without turning a private production codebase into a public repository.

---

## 👤 Author & Maintainer

**Ege Çağın Tepe**  
Electrical & Electronics Engineering — 4th Year  
Systems / AI Software Builder

[LinkedIn](https://www.linkedin.com/in/egecagintepe/) · [GitHub](https://github.com/egecagintepe) · [NovZon](https://novzon.net)

---

<div align="center">

*Private production system. Public engineering showroom.*

</div>

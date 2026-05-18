<div align="center">

```
███╗   ██╗ ██████╗ ██╗   ██╗███████╗ ██████╗ ███╗   ██╗
████╗  ██║██╔═══██╗██║   ██║╚══███╔╝██╔═══██╗████╗  ██║
██╔██╗ ██║██║   ██║██║   ██║  ███╔╝ ██║   ██║██╔██╗ ██║
██║╚██╗██║██║   ██║╚██╗ ██╔╝ ███╔╝  ██║   ██║██║╚██╗██║
██║ ╚████║╚██████╔╝ ╚████╔╝ ███████╗╚██████╔╝██║ ╚████║
╚═╝  ╚═══╝ ╚═════╝   ╚═══╝  ╚══════╝ ╚═════╝ ╚═╝  ╚═══╝
```

**An AI-powered web novel ecosystem — built from zero, no prior coding experience.**

[![Live](https://img.shields.io/badge/🌐_Live_Site-novzon.com.tr-3b82f6?style=for-the-badge)](https://novzon.com.tr)
[![Status](https://img.shields.io/badge/Status-Production-10b981?style=for-the-badge)](https://novzon.com.tr)
[![Commits](https://img.shields.io/badge/Commits-760%2B-8b5cf6?style=for-the-badge)](https://novzon.com.tr)
[![Started](https://img.shields.io/badge/Started-January_2026-f59e0b?style=for-the-badge)](https://novzon.com.tr)

</div>

---

## What Is NovZon?

NovZon is a **Turkish-language web novel platform** that automates the entire pipeline from raw EPUB source to a polished, gamified reading experience. It combines an AI translation engine, a writer's studio, and a reader-facing content platform into a single production system.

> Built entirely through AI-assisted development — operating as architect, product director, and QA while delegating implementation to AI agents. ~760 commits since January 24, 2026.

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                        novzon.com.tr                        │
├──────────────────┬───────────────────┬───────────────────────┤
│   Main Platform  │    Originals      │   Community (WIP)     │
│  Django + HTMX   │  React SPA (Vite) │   React + WebSocket   │
│  SEO-optimized   │  God Mode Studio  │   Nexus Forums        │
└──────────────────┴───────────────────┴───────────────────────┘
         │                   │
         ▼                   ▼
┌─────────────────┐  ┌──────────────────┐
│  Celery Workers │  │   Gemini AI API  │
│  EPUB Pipeline  │  │  Translation     │
│  Chunk Recovery │  │  Writing Coach   │
└─────────────────┘  └──────────────────┘
         │
         ▼
┌─────────────────────────────────────────┐
│         PostgreSQL + Redis              │
│  Novels / Chapters / Users / Economy    │
└─────────────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────┐
│    Docker → Nginx → Cloudflare Tunnel   │
│         Self-hosted                     │
└─────────────────────────────────────────┘
```

---

## Tech Stack

| Layer | Technology | Version |
|-------|-----------|---------|
| **Backend** | Python + Django | 3.10+ / 6.0.1 |
| **Database** | PostgreSQL | Latest |
| **Task Queue** | Celery + Redis | 5.4.0 / 5.2.0 |
| **Main Frontend** | Django Templates + HTMX + Tailwind | 4.4.2 |
| **Studio SPA** | React + Vite + TypeScript | 19.2 / 8.0 / 6.0 |
| **State Management** | Zustand | 5.x |
| **Animations** | Framer Motion + GSAP | 12.x / 3.x |
| **Rich Text Editor** | TipTap | Latest |
| **Graph UI** | XYFlow / React Flow | Latest |
| **AI** | Google Gemini | `gemini-2.5-flash-lite` |
| **Infrastructure** | Docker + Nginx + Cloudflare Tunnel | — |
| **Static Files** | WhiteNoise | — |

---

## Core Engineering Challenges Solved

### 1. AI Translation Pipeline with Chunk-Level Recovery
Built a Celery-based AI translation worker that processes novels as thousands of discrete text chunks via the Gemini API. The critical problem: **Django's `JSONField` mutation detection doesn't trigger saves on in-place dict modifications**, causing workers to silently lose progress on crash.

**Solution:** Forced dictionary reassignment + `refresh_from_db()` before every write, guaranteeing checkpoint persistence even when Docker containers die mid-translation.

```python
# The fix that saved thousands of API tokens
task.refresh_from_db()
updated_chunks = dict(task.chunks)  # force new object reference
updated_chunks[chunk_id] = result
task.chunks = updated_chunks        # trigger Django's change detection
task.save(update_fields=['chunks', 'updated_at'])
```

### 2. Hybrid Frontend Architecture
The deliberate choice to **not go full SPA**. The main reading platform uses Django Templates + HTMX for SEO performance and minimal TTFB. The writer's studio (Originals) uses a full Vite+React SPA only where complex state management is genuinely required. Two rendering strategies, one codebase.

### 3. EPUB Ingestion Engine
Background job system using `ebooklib` + BeautifulSoup4 that asynchronously parses, sanitizes (`bleach`), and chunks entire novel series without blocking web server threads. All database writes wrapped in `transaction.atomic()` for guaranteed integrity on structural failures.

### 4. MySQL → PostgreSQL Live Migration
Mid-development database migration with **2,941 production records** transferred — enabling pgvector support, JSONB fields, and proper graph queries for the community layer. Completed without data loss.

---

## Platform Features

### 📚 Main Site — Reader Platform
- Automated EPUB parsing and chapter ingestion pipeline
- AI translation engine with Gemini 2.5 Flash Lite
- Bionic Reading mode (client-side DOM manipulation, O(n) linear time)
- Zen Mode pagination — CSS `column-gap` scroll simulation
- RPG gamification: XP, ranks, reading streaks, history tracking
- Güç Taşı (Power Stone) virtual coin economy
- Google OAuth SSO
- Cross-device reading progress sync
- Redis-cached leaderboards and novel recommendations
- Schema.org Book + AggregateRating structured data

### ✍️ NovZon Originals — Writer's Studio
**God Mode Studio** — 6-pillar creative workbench inside a React SPA:

| Pillar | Function |
|--------|----------|
| Character Archive | Soul Architecture trait vectors + relationship mapping |
| Snowflake Engine | Fractal story planning (single sentence → full outline) |
| Plot Timeline | React Flow node-edge graph with timeline slider |
| Emotion Matrix | Radar chart tracking emotional beats per chapter |
| Magic/Power System Builder | Hard magic rule engine with cost/level definitions |
| World Atlas | Static image map with responsive X/Y coordinate pins |

- TipTap rich text editor with 3-second debounce autosave
- Zustand global state + localStorage persistence
- Context-aware AI assistant (last 500 words + lore context → Gemini)
- IsOwner object-level DRF permissions per novel
- SEO bot-detection middleware for public showcase pages

### 🏗️ Infrastructure
- Self-hosted 
- Full Docker containerization
- Cloudflare Tunnel — zero open inbound server ports
- Automated Celery beat task scheduling
- WhiteNoise static file serving with cache headers

---

## Development Approach

This project was built using an **AI-assisted development model** — operating as product architect and technical director while using AI agents for implementation. Every system design decision, architectural constraint, and product direction was owned by the human director.

**Key retrospective decisions:**
- ✅ Keeping the main site on Django/HTMX preserved SEO while React handles complexity where needed
- ✅ Self-hosting gave full infrastructure ownership with zero vendor lock-in
- ⚠️ Would start with PostgreSQL from day one — SQLite masked `JSONField` mutation bugs that cost significant debugging time

---

## Timeline

```
Jan 24, 2026  ── Project start. Zero prior coding experience.
Mar 2026      ── Production deployment reached (~70 days)
Apr 2026      ── Gamification engine, coin economy, AI Academy
May 2026      ── Originals God Mode Studio, React SPA, Gemini live
              ── PostgreSQL migration, TipTap editor
              ── 760+ commits across 150+ files, ~15,000+ LOC
```

---

## Live

**[novzon.com.tr](https://novzon.com.tr)** — Feel free to inspect the DOM and Network tab.

---

<div align="center">

**Ege Çağın Tepe** 

[napryzon@gmail.com](mailto:napryzon@gmail.com)

</div>

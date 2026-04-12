# U.L.T.R.O.N

**Universal Lifestyle & Time Resource Optimisation Nexus**

*Your AI-Powered Life Assistant*

---

## What is ULTRON?

ULTRON is a personal AI assistant that replaces the dozen fragmented apps you use to manage daily life — meal planning, grocery shopping, calendar, expenses, inventory — with a single unified system powered by an AI agent layer.

Instead of switching between recipe apps, shopping list apps, calendar apps, expense trackers, and reminders, you talk to one AI assistant that manages everything through a unified backend server.

---

## The Problem

Managing life is a full-time job. Every week you face the same questions:

- **What should we cook this week?** — Browsing recipes, checking what's in the fridge, planning meals
- **Did I already buy that?** — Fragmented shopping lists across notes, apps, and memory
- **Where did my money go?** — Receipts piling up, no clear picture of spending
- **What's expiring in the fridge?** — Food waste from poor inventory tracking

Each of these has its own app, its own login, its own data silo. ULTRON unifies them under one AI-powered system.

---

## Architecture

ULTRON has three distinct layers:

```
Agent (Claude Dispatch / OpenClaw / NemoClaw)
  |
  |--- ULTRON Server MCP (data management)
  |       meal_plan, add_expense, create_event,
  |       check_inventory, shopping_list, upload_receipt
  |
  |--- Browser MCP (Playwright) (web automation)
          DMart purchasing, price checking
```

### 1. ULTRON Server (Data Layer)

A FastAPI backend that stores and manages all life data. It does NOT do shopping or browser automation — it is purely a data layer.

**Features exposed as MCP tools:**
- **Recipes & Meal Plans** — Weekly meal planning, recipe database, dietary preferences
- **Shopping Lists** — Store-tagged items (LIDL, ICA, Himalayas, etc.), per-shop view and total items view
- **Calendar & Events** — Event creation with alarm notifications, recurring events, conflict detection
- **Expense Tracking** — Agent (VLM) looks at receipt photos/PDFs directly, creates expense entries, attaches original receipt to server for future reference and fact-checking
- **Inventory Management** — Food items with expiry tracking, household items with warranty info, low-stock alerts
- **Photo/PDF Upload** — Receipts and documents stored for verification and reference

**Database:** SQLite for MVP, PostgreSQL for production

**Key design principle:** The server is agent-agnostic. It exposes REST API endpoints wrapped as MCP tools. Any MCP-compatible agent can connect to it.

### 2. Browser MCP (Web Layer)

A separate Playwright-based MCP for web automation tasks:

- **Sweden:** Agent tags shopping list items with the best store (LIDL, ICA, Himalayas). User shops manually with the optimized per-store list.
- **India (DMart):** Agent uses Browser MCP to automate purchasing directly on DMart's platform for supported cities.

### 3. Agent Layer (Intelligence)

ULTRON is agent-agnostic. All agents run locally on your machine. The difference is what AI brain powers them:

| Agent | Brain | Audio | IoT | Cost |
|-------|-------|-------|-----|------|
| **Claude Dispatch** | Anthropic Claude API (cloud) | No | No | ~210 SEK/mo ($20) |
| **OpenClaw + Cloud API** | OpenAI API with OAuth tokens (cloud) | Yes | Yes | ~210 SEK/mo ($20) |
| **OpenClaw + Local LLM** | Gemma 4 on local GPU | Yes | Yes | One-time hardware cost |

**Note:** Anthropic subscription based API key is currently banned for OpenClaw usage. OpenAI's subscription model provides token-unlimited OAuth API access.

**Why agent-agnostic matters:** Start with Claude Dispatch today (already working). Switch to OpenClaw tomorrow for audio + IoT. Add a local LLM later for full privacy. The server doesn't care — it just serves data via MCP.

---

## Current State (Phase 1)

Claude Dispatch + Mealie MCP is already running:
- Claude Desktop with Mealie MCP for recipe management and meal planning
- Playwright MCP for web automation (price checking)
- Connected to Gmail, Google Calendar, Slack, WhatsApp via MCP

This proves the concept works. ULTRON is the next step — replacing Mealie with a unified server that handles everything.

---

## Features in Detail

### Smart Shopping Lists

Shopping lists aren't just lists — they're store-optimized:

- Agent analyzes items and tags each with the best store to buy from
- **Per-Store View:** See what to buy at LIDL (5 items), ICA (3 items), Himalayas (2 items)
- **All Items View:** See everything consolidated with store annotations
- In India, the agent can directly purchase from DMart via browser automation

### Expense Tracking

No OCR pipeline needed — the agent IS a VLM (Vision Language Model):

1. User takes a photo of a receipt or has a PDF
2. Agent looks at the image directly and extracts expense data
3. Agent creates expense entries via server MCP
4. Agent uploads the original receipt file to the server for archival and fact-checking

### Calendar with Notifications

- Natural language event creation ("remind me about the dentist next Tuesday at 2pm")
- Alarm notifications at configurable times before events
- Google Calendar integration or private calendar server
- Conflict detection for overlapping events

### Inventory Management

- Track food items with expiry dates, get alerts 3 days before expiry
- Track household items with warranties and purchase dates
- Agent suggests recipes using items about to expire
- Low stock alerts and automatic shopping list suggestions

---

## Mobile App

A phone app that syncs with the ULTRON server:

1. **UI/UX Design in Figma** — Hire a university intern for design work
2. **Figma MCP accelerates development** — Design-to-code bridge
3. **Cross-platform app** — Push notifications, quick-add shortcuts, offline sync, receipt camera

The app provides:
- Dashboard with today's meals, calendar events, low-stock alerts
- Shopping list with color-coded store tags
- Expense summary with budget tracking
- App shortcuts for quick actions (add item, take receipt photo)

---

## MCP Security Model

When exposed as a public service, security is critical:

- **Authentication:** OAuth per user, JWT tokens
- **Authorization:** Row-level database security, role-based access control
- **Isolation:** Each MCP tool is scoped to the authenticated user's data only. My Gmail OAuth ensures only my email is accessible. Similarly, ULTRON accounts use OAuth so each user's agent can only access that user's data.

---

## Interface Options

| Interface | Pros | Cons |
|-----------|------|------|
| **Claude App (Dispatch)** | Built-in, polished UI, handles text + images | No audio input/output |
| **WhatsApp / Discord** | On everyone's phone, supports audio messages | Limited file uploads |
| **Custom App + OpenClaw** | Full control, PDFs/images/audio/voice, STT/TTS | Needs development |

**Recommendation:** Start with WhatsApp for daily use. Build a custom app as OpenClaw matures and audio/voice becomes essential.

---

## Trust & Reliability

AI agents make mistakes. ULTRON uses a three-tier trust system:

| Tier | Actions | Behavior |
|------|---------|----------|
| **Full Autonomy** | Read data, suggestions, reminders | Agent acts freely |
| **Confirm Before Acting** | Add expenses, modify calendar, update inventory | Agent proposes, user approves |
| **User Only** | Delete data, purchases, credential changes | Human-only, never delegated |

Failure examples to guard against:
- VLM misreads a receipt total
- Wrong item deleted from inventory
- Calendar event created on wrong date

Systematic evals will measure agent accuracy before expanding autonomy to higher tiers.

---

## Infrastructure & Cost

### Monthly Subscriptions (Starting Tier)

| Item | SEK/mo | INR/mo | USD |
|------|--------|--------|-----|
| Claude Pro (Dispatch) | ~210 | ~1,700 | $20/mo |
| OpenAI Plus (OpenClaw) | ~210 | ~1,700 | $20/mo |
| VPS Hosting (Hetzner) | ~50 | ~430 | ~5/mo |
| Figma Professional | ~125 | ~1,020 | $12/editor/mo |
| Domain + SSL | ~10/mo equiv | ~85/mo equiv | $10-15/yr |

**Minimum viable cost: ~595 SEK/mo (~4,850 INR/mo)**

### Upgrade Tiers (When Needed)

- Claude Max: $100 or $200/mo for higher usage
- OpenAI Pro: $100 or $200/mo (OAuth API, subscription-based not token-based)

### One-Time Hardware (Optional, for Local LLM)

| Hardware | SEK | INR |
|----------|-----|-----|
| Jetson Nano (data server only) | ~5,250 | ~42,500 |
| Mac Studio | ~31,500-52,500 | ~2.5-4.25L |
| GPU Workstation (RTX 5090) | ~63,000 | ~5L+ |

**Note:** Jetson Nano is for hosting the ULTRON data server, NOT for LLM inference. Local LLM (Gemma 4) needs a Mac Studio or GPU workstation.

---

## Hosting Options

| Option | Pros | Cons |
|--------|------|------|
| **VPS (Hetzner/DigitalOcean)** | Always accessible, easy HTTPS, cheap (~50 SEK/mo) | Needs domain, monthly cost |
| **Local (Jetson Nano)** | Privacy-first, one-time cost, IoT-ready | Needs VPN (ZeroTier), limited when traveling |

**Recommendation:** Develop locally, host on VPS for reliability. Use Jetson Nano later as an IoT gateway for smart home integration.

---

## Roadmap

| Phase | Timeline | Focus | Status |
|-------|----------|-------|--------|
| **Phase 1** | Now | Claude Dispatch + Mealie MCP | Running |
| **Phase 2** | 2-3 months | Super Server MVP — SQLite, FastAPI, core features | Next |
| **Phase 3** | 3-6 months | Mobile App (Figma design) + MCP Tools Layer | Planned |
| **Phase 4** | 6-12 months | OpenClaw Agent + IoT Bridge (CCTV, lights) | Vision |

---

## Presentation

See [ULTRON_Presentation.pdf](ULTRON_Presentation.pdf) for the full 29-slide deck covering the vision, architecture, features, cost, and roadmap.

---

## Contact

Devadharshani Aingaramoorthy & Kishore Kumar

devadharshani.a@gmail.com | kkishore9891@gmail.com

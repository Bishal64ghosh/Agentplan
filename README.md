

# Agentplan
> Autonomous AI productivity agent. Reads your tasks, weighs deadlines, and tells you exactly what to do next.
Agentplan turns a messy task list into a focused daily plan. It prioritizes work with AI, generates a time-blocked schedule, runs focus sessions, and surfaces weekly insights — all in a clean, keyboard-friendly UI.
---
## ✨ Features
- **Today view** — AI-prioritized daily plan with a single "next task" recommendation and reasoning.
- **Tasks** — Full task queue with AI-powered subtask breakdown, priorities, deadlines, and estimates.
- **Focus timer** — Link a task, run a session, and auto-log time.
- **Insights** — Weekly productivity score, completion rate, and focus rhythm charts.
- **Google Calendar sync** — Push your generated schedule to your calendar.
- **Auth** — Email/password + Google sign-in via Lovable Cloud.
---
## 🧱 Tech Stack
- **Framework:** [TanStack Start](https://tanstack.com/start) v1 (React 19, SSR, server functions)
- **Build:** Vite 7
- **Styling:** Tailwind CSS v4 + shadcn/ui
- **Routing:** TanStack Router (file-based, `src/routes/`)
- **Data:** TanStack Query
- **Backend:** Lovable Cloud (Postgres, Auth, Storage) with RLS
- **AI:** Lovable AI Gateway (prioritization, subtask breakdown, schedule generation)
- **Deploy target:** Cloudflare Workers (edge)
---
## 🚀 Getting Started
### Prerequisites
- [Bun](https://bun.sh) (recommended) or Node 20+
### Install & run
```bash
bun install
bun run dev
```
The app starts at `http://localhost:8080`.
### Environment
The `.env` file is auto-managed by Lovable Cloud and contains:
```
VITE_SUPABASE_URL=...
VITE_SUPABASE_PUBLISHABLE_KEY=...
VITE_SUPABASE_PROJECT_ID=...
```
Do not edit these by hand.
---
## 📁 Project Structure
```
src/
├── routes/                  # File-based routes (TanStack Router)
│   ├── __root.tsx           # App shell (html/head/body, providers)
│   ├── index.tsx            # / — Today view
│   ├── tasks.tsx            # /tasks
│   ├── focus.tsx            # /focus
│   ├── analytics.tsx        # /analytics
│   ├── auth.tsx             # /auth — sign in / sign up
│   ├── _authenticated/      # Protected layout (redirects to /auth)
│   │   ├── route.tsx
│   │   └── settings.tsx     # /settings
│   └── api/public/          # Public HTTP endpoints (OAuth callbacks, webhooks)
├── components/              # UI components
│   └── ui/                  # shadcn/ui primitives
├── lib/
│   ├── ai.functions.ts      # AI server functions (prioritize, schedule, breakdown)
│   ├── google.functions.ts  # Google Calendar sync
│   ├── store.ts             # Client state
│   └── types.ts             # Shared types (Task, Schedule, etc.)
├── integrations/supabase/   # Auto-generated backend client (do not edit)
├── hooks/
├── styles.css               # Tailwind v4 theme tokens
└── router.tsx               # Router setup
```
---
## 🔐 Auth & Routes
- Public routes: `/`, `/auth`, `/tasks`, `/focus`, `/analytics`
- Protected routes live under `src/routes/_authenticated/` and redirect to `/auth` when signed out (e.g. `/settings`).
- Sign-in methods: email/password and Google OAuth.
---
## 🧠 AI
All AI calls go through the **Lovable AI Gateway** (no API key needed). Server functions in `src/lib/ai.functions.ts` handle:
- Task prioritization with per-task reasoning
- Daily schedule generation
- Subtask breakdown
---
## 📜 Scripts
```bash
bun run dev       # start dev server
bun run build     # production build
bun run start     # serve built app
bun run lint      # eslint
```
---
## 🌐 Deployment
The app is built for Cloudflare Workers and deployed via Lovable.
- **Preview:** https://id-preview--a7852ca7-cd1d-4161-8244-8608b27fc0be.lovable.app
- **Production:** https://effortless-daily-ai.lovable.app
To publish a new version, use the **Publish** button in the Lovable editor.
---
## 📝 License
Private project. All rights reserved.

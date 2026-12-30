# Atlera Timer

Distraction-free Pomodoro study timer with timestamp-accurate countdowns, ambient soundscapes, YouTube search, and session analytics.

**Live Demo:** [https://atlera-timer.vercel.app](https://atlera-timer.vercel.app) · **Companion App:** [Pledgeon](https://pledgeon.vercel.app/) · **Team Site:** [https://team-alum.vercel.app](https://team-alum.vercel.app)

---

## Screenshot

![Atlera Timer](public/og-image.png)

---

## Features

- Timestamp-based Pomodoro cycle engine (zero background-tab drift).
- Synthesized Web Audio chimes and ambient sounds (gentle rain, white noise).
- Daily focus goal, 7-day rhythm chart, session log, and JSON export/import.
- Optional YouTube music search proxy (`/api/youtube-search`) and Supabase cloud playlist sync.
- Analytics endpoint (`/api/analytics`), themes, and keyboard shortcuts (`Space`, `Alt+R`).

## Tech Stack

- **Frontend:** React 19, Vite, Lucide React, `canvas-confetti`, Web Audio API
- **Backend / Sync:** Supabase Auth & PostgreSQL (RLS), Vercel Serverless (`/api/analytics`, `/api/youtube-search`)

## System Architecture

```mermaid
flowchart LR
    U[Browser: React 19 + Vite SPA] -->|Local| LS[(localStorage)]
    U -->|Optional Auth/Sync| SB[(Supabase Postgres + RLS)]
    U -->|Proxy| YT[/api/youtube-search/]
    U -->|Events| AN[/api/analytics/]
```

## Getting Started

```bash
npm install
npm run dev
```

Build: `npm run build` · Lint: `npm run lint`. Copy `.env.example` to `.env.local` for optional Supabase sync; set `YOUTUBE_API_KEY` server-side for search.

## Credits

Created by Sudarshan Hadmode. Contributor: Soham Takale.

## License

License notice and copyright holder pending confirmation (default proposal: Proprietary — All rights reserved).

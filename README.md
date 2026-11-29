<div align="center">

# HackerNews Clone

**Hacker News rebuilt with Next.js 15 — stories, nested comments, lazy loading.**

![Next.js](https://img.shields.io/badge/Next.js_15-000000?style=flat-square&logo=next.js&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=flat-square&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwind-css&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green?style=flat-square)

**[hackersnew.vercel.app →](https://hackersnew.vercel.app)**

</div>

---

## Demo

[![Project walkthrough](https://cdn.loom.com/sessions/thumbnails/baadad4f8e0840e38f2f287aac3aefbd-with-play.gif)](https://www.loom.com/share/baadad4f8e0840e38f2f287aac3aefbd)

---

## Architecture

```mermaid
flowchart LR
    U([User]) -->|Request| N[Next.js App Router]
    N -->|stories / items| H[HN Firebase API]
    H -->|JSON| N
    N -->|SSR + client hydration| U
    N -->|Deploy| V[Vercel Edge]

    style U fill:#238636,color:#fff
    style V fill:#000,color:#fff
```

---

## Stack

| Layer | Tech |
|---|---|
| Framework | Next.js 15 App Router |
| Styling | Tailwind CSS |
| Language | TypeScript |
| Data | HN Firebase API |
| Deploy | Vercel |

## Features

- Browse by category: top, new, best, ask, show, jobs
- Nested comment threads with expand / collapse
- Lazy load more comments on demand
- Fully responsive

## Tech Stack Overview

[![Tech stack walkthrough](https://cdn.loom.com/sessions/thumbnails/5550319fb2a6484faa1d4b26a2afeb4b-with-play.gif)](https://www.loom.com/share/5550319fb2a6484faa1d4b26a2afeb4b)

## Getting Started

```bash
git clone https://github.com/raunakgurud09/hackernews.git
cd hackernews
pnpm install
pnpm dev
```

Open `http://localhost:3000`.

## License

MIT
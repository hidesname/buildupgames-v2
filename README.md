# BuildUp Games

<p align="center">
  <img src="https://img.shields.io/badge/Next.js-14-000000?logo=nextdotjs&logoColor=white" alt="Next.js 14" />
  <img src="https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black" alt="React 18" />
  <img src="https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-3.4-06B6D4?logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Framer_Motion-11-0055FF?logo=framer&logoColor=white" alt="Framer Motion" />
</p>

<p align="center">
  <a href="https://buildupgames-v2.vercel.app"><strong>Live demo → buildupgames-v2.vercel.app</strong></a>
</p>

Marketing and publishing site for **BuildUp Games**, a Roblox studio that develops, scales, and acquires experiences. The site presents the studio, its live game catalog, the team, and a contact path for publishing and partnership inquiries.

## Overview

This is a Next.js App Router project with a single-page home experience and a dedicated games catalog. Copy, navigation, games, and team details live in one config file. Live concurrent players, visits, favorites, thumbnails, and team avatars come from Roblox public APIs through first-party route handlers.

## Key features

- **Hero** with a parallax background and live total CCU / visits, refreshed on a one-minute wall-clock cadence with a visible countdown
- **About** section with live portfolio stats: CCU, visits, favorites, and game count
- **Featured experiences** on the home page, plus a full [`/games`](https://buildupgames-v2.vercel.app/games) catalog that reorders cards by current players
- **Game cards** with Roblox thumbnails, live playing counts, and visit totals
- **Team** cards that pull live Roblox display names and avatars, with Discord and Roblox profile links
- **Contact form** with topic selection, client and server validation, and email delivery through Resend
- **Smooth scrolling** via Lenis, including in-page anchor navigation
- **SEO** metadata, Open Graph and Twitter cards, `sitemap.xml`, and `robots.txt`
- **Optional Plausible analytics**, enabled only when a domain is set

## Tech stack

| Layer | Tools |
| --- | --- |
| Framework | Next.js 14 (App Router), React 18, TypeScript |
| Styling | Tailwind CSS, custom design tokens in `src/app/globals.css` |
| Motion | Framer Motion, Lenis |
| Forms | React Hook Form, Zod, `@hookform/resolvers` |
| Email | Resend |
| Icons | Lucide React |
| Data | Roblox Universes, Games, Thumbnails, and Users APIs |

## Local setup

**Requirements:** Node.js 18.17 or later, npm.

```bash
git clone https://github.com/hidesname/buildupgames-v2.git
cd buildupgames-v2
npm install
cp .env.example .env.local
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

Other scripts:

```bash
npm run build   # production build
npm run start   # serve the production build
npm run lint    # ESLint
```

### Environment variables

Copy `.env.example` to `.env.local` and fill in real values. Do not commit `.env.local`.

| Variable | Purpose |
| --- | --- |
| `NEXT_PUBLIC_SITE_URL` | Canonical URL used in metadata, Open Graph tags, and the sitemap |
| `NEXT_PUBLIC_PLAUSIBLE_DOMAIN` | Plausible site domain. Leave empty to disable analytics |
| `RESEND_API_KEY` | Resend API key for contact-form email. Required in production |
| `CONTACT_TO_EMAIL` | Inbox that receives contact-form submissions |
| `CONTACT_FROM_EMAIL` | `From:` address. Must be a verified domain in Resend |

Without `RESEND_API_KEY`, local development logs the contact payload and returns success so the form can still be exercised. Production returns `503` if the key is missing.

Roblox stats and team avatars use public Roblox APIs and do not need extra keys.

## Project structure

```
src/
  app/
    layout.tsx                 fonts, metadata, analytics
    page.tsx                   home page sections
    games/page.tsx             full games catalog
    globals.css                design tokens and utilities
    api/
      contact/route.ts         contact form → Resend
      roblox-stats/route.ts    live CCU, visits, favorites, thumbnails
      roblox-user/route.ts     team Roblox names and avatars
    sitemap.ts
    robots.ts
  components/
    providers/smooth-scroll.tsx
    sections/                  Navbar, Hero, About, Experiences, Team, Contact, Footer
    ui/                        Logo, GameCard, motion primitives
  lib/
    site-config.ts             site copy, games, team, nav, and social links
    use-poll-with-countdown.ts wall-clock polling helper
    utils.ts                   class names, number formatting, nav hrefs
```

## Editing content

Update copy, games, team members, contact options, and social links in **`src/lib/site-config.ts`**. Save the file and the pages pick up the change.

Each game needs a Roblox `placeId` and public URL. The stats route resolves the universe ID, then fetches live player counts, visits, favorites, and a thumbnail.

## API routes

| Route | Behavior |
| --- | --- |
| `GET /api/roblox-stats` | Live stats for every configured game. Responses are uncached so CCU stays current |
| `GET /api/roblox-user?ids=` | Roblox usernames, display names, and avatar headshots. Cached for 5 minutes |
| `POST /api/contact` | Validates the form, rate-limits to 5 requests per IP per hour, and sends mail through Resend |

The home page and games catalog poll `/api/roblox-stats` every 60 seconds, aligned to the wall clock.

## Deploying to Vercel

1. Import this repository in Vercel.
2. Add the environment variables above in Project Settings → Environment Variables.
3. Deploy. Pushes to `main` can auto-deploy from the Vercel project.

The current production demo is [https://buildupgames-v2.vercel.app](https://buildupgames-v2.vercel.app).

## Notes

- `prefers-reduced-motion` is respected in CSS and in the scroll-reveal helpers.
- Keyboard focus rings use `:focus-visible`.
- Game card thumbnails load from the Roblox CDN with a plain `<img>` tag. The logo, about photo, and team avatars use `next/image`.

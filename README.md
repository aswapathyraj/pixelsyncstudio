# PixelSync Studio — Official Website

PixelSync Studio's official marketing website: a premium, dark-first single-page site for a digital design and development studio based in Kerala, India.

Live site: https://pixelsyncstudio.vercel.app  
Instagram: https://www.instagram.com/pixelsyncweb/

## Overview

PixelSync Studio is a digital design and development studio website built to present services, process, studio positioning, FAQs, and a project inquiry flow in one polished brand experience. The site is implemented as a React + TypeScript single-page application with a dark-default visual system, a matching light theme toggle, and motion that respects reduced-motion preferences.

## Problem

A new studio needed a credible web presence that clearly explained what PixelSync offers (web design, web apps, UI/UX, full-stack development), built trust without fake client work, and gave visitors a simple way to start a project inquiry.

## Solution

The project delivers a branded, responsive one-page website with structured sections (Hero, Services, About, Process, Portfolio, Why PixelSync, FAQ, Contact, Footer), reusable UI components, and a contact form that works without a backend by default. The design uses a token-based theme system so dark and light modes share the same brand language.

## Key Features

- **Branded hero and studio positioning:** clear value proposition, location/context, and primary calls to action.
- **Services showcase:** four service areas (Web Design, Web Apps, UI/UX Design, Full-Stack Development) with capability lists.
- **Process and trust sections:** About, Process, Why PixelSync, and FAQ sections that explain how the studio works.
- **Portfolio-ready Work section:** renders from a typed data file (`src/data/projects.ts`); intentionally empty at launch so no fictional client work is shown. Adding a real project object displays it automatically.
- **Project inquiry form:** validates input and opens the visitor's email app with a pre-filled message to `pixelsyncweb@gmail.com` by default (no fake submission).
- **Optional silent form delivery:** if `VITE_FORM_ENDPOINT` is configured, the form POSTs JSON to a real endpoint (Formspree/Web3Forms/custom). On endpoint failure it falls back to the mailto flow.
- **Dark/light theme:** dark is the default brand experience; light theme uses matching brand tokens and a theme toggle persisted in local storage.
- **Accessibility and motion care:** semantic sections, skip-to-content link, labeled form fields, keyboard-friendly navigation/mobile menu, visible focus styles, and `prefers-reduced-motion` support.

## Tech Stack

- **Frontend:** React 19, TypeScript (strict), Vite 8
- **Styling:** Tailwind CSS v4 (`@tailwindcss/vite`), CSS variables/design tokens
- **Animation:** Framer Motion
- **Icons:** lucide-react (plus custom brand icon components)
- **Tooling:** oxlint, TypeScript build checks (`tsc -b`)
- **Deployment target:** Static frontend build (`dist/`) suitable for Vercel/static hosting

## Architecture / Flow

This is a frontend-only static SPA (no application backend or database).

1. **Browser loads the Vite/React app** (`index.html` + `src/main.tsx`).
2. **`App.tsx` composes the page** as a single-page layout: Navbar, Hero, Services, About, Process, Portfolio, Why PixelSync, FAQ, Contact, Footer.
3. **UI components render content** from typed local data/config (`src/data/services.ts`, `src/data/faqs.ts`, `src/data/projects.ts`, nav data).
4. **Theme state** is handled by a shared `useTheme` hook (dark default, persisted to `localStorage`) and applied through CSS tokens.
5. **Contact form** validates user input on the client.
6. **Delivery path:** if `VITE_FORM_ENDPOINT` is set, the form POSTs JSON to the configured endpoint; otherwise it builds a `mailto:` link to `pixelsyncweb@gmail.com` with the typed details pre-filled.

## Database / Backend

- **Database:** None (content is static/typed in source).
- **Backend/API:** None required for the default site behavior. Optional external form endpoint can be configured for silent inquiry delivery.

## Auth / Permissions

- No authentication or user accounts.
- Public marketing website; contact form is open to visitors.

## Challenges & Decisions

- **No fake portfolio content:** the Work section is data-driven but intentionally empty until real projects exist, avoiding fictional case studies.
- **Reliable contact without a backend:** default mailto handoff guarantees the form never fakes delivery; optional endpoint mode adds silent delivery without breaking the fallback.
- **Theme consistency:** dark/light modes required shared token mapping and logo/asset variants so the brand stays consistent across themes.
- **Polish with accessibility:** animations and visual effects were added while keeping keyboard access, semantic structure, and reduced-motion behavior.

## Outcome

- A production-ready PixelSync Studio website with branded sections, responsive layout, theme switching, and a working inquiry flow.
- A maintainable structure where services/FAQs/projects can be updated through typed data files.

## Setup

```bash
npm install
npm run dev
```

## Scripts

```bash
npm run dev      # start Vite dev server
npm run build    # type-check and build production assets
npm run preview  # preview production build
npm run lint     # run oxlint
```

## Contact Form Configuration (Optional)

Default: opens the visitor's email app with a pre-filled inquiry to `pixelsyncweb@gmail.com`.

For silent delivery:

```bash
cp .env.example .env
# set VITE_FORM_ENDPOINT to your Formspree/Web3Forms/custom endpoint
```

## Notes

- Replace placeholder domain references (`https://www.pixelsyncstudio.example/`) in `index.html`, `public/robots.txt`, and `public/sitemap.xml` when the final production domain is live.
- Add real portfolio entries in `src/data/projects.ts` to populate the Work section.

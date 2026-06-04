# TECHNEXT TECHNOLOGIES — Official Website

Premium technology agency website built with **Next.js 15**, **TypeScript**, **Tailwind CSS**, and **Framer Motion**.

## Tech Stack

- **Framework**: Next.js 15 (App Router)
- **Language**: TypeScript
- **Styling**: Tailwind CSS + Custom CSS Design System
- **Animations**: Framer Motion
- **Fonts**: Cormorant Garamond · DM Sans · Space Grotesk (Google Fonts)
- **Deployment**: Vercel

## Getting Started

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to view the site.

## Project Structure

```
/app
  layout.tsx       → Root layout with metadata & fonts
  page.tsx         → Main page (assembles all sections)
  globals.css      → Design system: variables, utilities, animations

/components
  Navbar.tsx       → Sticky nav with mobile menu
  Hero.tsx         → Canvas particles, mouse glow, animated headline
  About.tsx        → Mission, approach, commitment cards
  Services.tsx     → 8-service grid with 3D hover cards
  WhyUs.tsx        → Animated counters + feature list
  Contact.tsx      → Contact form + info panels
  Footer.tsx       → Links, emails, CTA
```

## Deploy to Vercel

1. Push this project to a GitHub repository
2. Connect the repo to [vercel.com](https://vercel.com)
3. Deploy — zero configuration required

Or use the Vercel CLI:

```bash
npm i -g vercel
vercel --prod
```

## Key URLs

| Purpose | URL |
|---|---|
| Book Appointment | https://sites.google.com/view/technexttechnologies/appointment_1?authuser=0 |
| Staff Login | https://sites.google.com/view/technexttechnologies/staff-login?authuser=0 |
| Website | https://www.technexttechnologies.in |

---

© 2026 TECHNEXT TECHNOLOGIES. All Rights Reserved.

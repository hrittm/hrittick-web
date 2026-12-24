# hrittick.

Source code for my personal website and portfolio — minimalist monochrome design, static output, zero UI frameworks.

**[→ hrittick.vercel.app](https://hrittick.vercel.app)**

![preview](public/image.png)

---

## Features

- **Monochrome terminal aesthetic** — black-and-white palette with `Bricolage Grotesque` typography and zero external CSS/UI frameworks.
- **Interactive dot-grid background** (`Background.astro`) — canvas grid with cursor repulsion, click/tap ripples, subtle idle wave, and `.prose` dimming on blog posts.
- **Terminal cursor trail** (`CursorTrail.astro`) — `0 1 > _`-style character trail with `mix-blend-mode: difference`, disabled automatically on touch devices and when `prefers-reduced-motion` is enabled.
- **Letter-scramble hero & terminal menu** — width-locked character scramble on load and hover, plus `>` prompt hover transitions.
- **Markdown blog & RSS** — powered by Astro Content Collections with an auto-generated `/rss.xml` feed.

---

## Pages

- `/` — Hero with live local clock (`Asia/Dhaka`) and navigation menu
- `/about/` — Short bio & quick facts
- `/work/` — Selected projects
- `/skills/` — Tools & technologies
- `/blog/` — Writing & notes (`/rss.xml` feed)
- `/contact/` — Email & social links

---

## Stack

| Layer | Choice |
|---|---|
| Framework | [Astro 7](https://astro.build) (static output) |
| Styling | Vanilla CSS (`src/styles/global.css`) |
| Content | Astro Content Collections (Markdown) |
| RSS | `@astrojs/rss` |
| Font | Bricolage Grotesque (Google Fonts) |
| Hosting | [Vercel](https://vercel.com) |

---

## Local development

```bash
git clone https://github.com/hrittm/hrittick-web.git
cd hrittick-web
npm install
npm run dev       # http://localhost:4321
npm run build     # production build → dist/
npm run preview   # preview dist/ locally
```

---

THANKS ^-^

# Mente que Sana · Retreat website

🇬🇧 English · 🇪🇸 [Español](README.es.md)

Website for **Mente que Sana**, a two-day retreat in the Sacred Valley of Cusco, Peru, combining psychoneuroimmunology, neuroscience and Andean wisdom. The site presents the program, venues, date calendar and pricing, and turns visits into leads through a contact form and WhatsApp.

## Features

- **Narrative home page:** hero, manifesto, scientific introduction, seat counter, testimonials and call to action.
- **Experience:** program timeline and what's included.
- **Venues** with one page per venue (`/sedes/:slug`); the legacy `/lugar` route redirects to `/sedes/urubamba`.
- **Calendar** of dates, including a half-day option.
- **Pricing** and **community** pages.
- **Contact:** reactive form, WhatsApp card and location map.
- **Bilingual** Spanish/English through a custom language service (`core/i18n`).
- **SSR and prerendering:** the main routes are generated as static HTML at build time.

## Tech stack

| Layer | Technology |
|---|---|
| Framework | Angular 20 (standalone) + Angular SSR |
| Styles | SCSS with design tokens (`_variables`, `_mixins`, `_typography`), fully custom, no UI library |
| Animations | Angular Animations (route transitions and micro-interactions) |
| Forms | Reactive Forms |
| Deployment | GitHub Actions → FTP to Hostinger |

### Visual identity

**Tierra Viva** look. Typefaces: Cormorant Garamond (headings), Cinzel (subheadings), Lato (body) and Space Mono (labels, prices and data). The palette lives in `src/styles/_variables.scss` and is also exposed as CSS variables on `:root`.

## Project structure

```text
src/app/
├── core/components/      # navbar, footer
├── core/i18n/            # language service and ES/EN copy
├── features/             # home, experience, sedes, place, calendar, pricing, community, contact
└── shared/               # reusable components, directives and animations
```

## Local development

```bash
npm install
npm start                       # http://localhost:4200
npm run build                   # SSR + prerender build
npm run serve:ssr:mente-que-sana
```

## Deployment

Every push to `master` runs `.github/workflows/deploy.yml`, which builds the site and uploads it to Hostinger over FTP.

---

Built by [Juan Diego Huamán](https://www.linkedin.com/in/juandiegohuaman/) · [NeoWeb](https://neoweb.website)

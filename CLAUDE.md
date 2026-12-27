# IloFit website

Website of IloFit, Ilona Salomäki's personal training business in Turku, Finland. Live at https://ilofit.com.

## Working rules

- **Ask before pushing.** Netlify publishes whatever reaches `main`.
- Run `npm run build` before committing. There is no test suite, so also check changed pages in the browser, on mobile and desktop widths.
- Never invent prices, dates, places, qualifications or service details. If something is missing, ask, or mark it clearly as unfinished.
- Text supplied by Ilona or Ville goes in as written. Fix obvious typos and say which ones; suggest any other change instead of making it.
- Keep to the requested change. Report other problems you notice rather than fixing them in passing.

## Commands

- `npm run dev`: local site at http://localhost:4321
- `npm run build`: production build into `dist/`
- `npm run preview`: serve the production build

## How the site is built

- Astro 5 static site with Tailwind CSS v4. No React or other JS framework; use vanilla JS in `<script>` tags.
- Pages are in `src/pages/`, shared parts in `src/components/`. There is no CMS: text lives in the `.astro` files, often in a `const c = {…}` object at the top.
- Colours and text sizes are defined in `src/styles/global.css`. Fonts are configured in `astro.config.mjs` and self-hosted.
- When removing or renaming a page, add a redirect in `public/_redirects`.
- Pages that search engines should not list need `noindex` on the layout and an exclusion in the sitemap filter in `astro.config.mjs`.

## Content

- Everything visitors see is in Finnish, including page titles, descriptions and alt texts.
- Service names, prices and links repeat across the site. When one changes, search all of `src/` and check:
  - the service's own page, including its `description`
  - the front page cards (`src/components/sections/ServicesGrid.astro`)
  - the navigation and footer (`src/components/layout/`)
  - the form options in `varaa.astro`, `yhteystiedot.astro` and `taustatietolomake.astro`

## Design

- Cormorant Garamond for headings, DM Sans for body text.
- Pink is for coaching services, teal for programmes, sand for travel.
- Use `pink-dark` for pink text on light backgrounds. Plain `pink` is too pale to read there; keep it for surfaces and accents.

## Images

- Images are `.webp` files in `public/images/`.
- Convert photos to sRGB before encoding to WebP. iPhone photos use a wider colour profile and look washed out otherwise.

## Forms

- `varaa` and `yhteystiedot` use Netlify Forms. Netlify detects the fields at build time, so take care when renaming or adding any.
- `taustatietolomake` uses Web3Forms, which is a separate service with its own dashboard.
- Recipients are set in those dashboards, not in this repo.

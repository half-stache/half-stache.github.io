<p align="center">
  <img src="docs/brand/readme-banner.svg" alt="half-stache.github.io: public portfolio, project pages, brand sheet, and llms.txt index." width="100%">
</p>
<p align="center">
  <img src="docs/brand/badges/stack.svg" alt="stack: Astro">&nbsp;
  <img src="docs/brand/badges/host.svg" alt="host: GitHub Pages">&nbsp;
  <img src="docs/brand/badges/seo.svg" alt="seo: check:seo">&nbsp;
  <img src="docs/brand/badges/hygiene.svg" alt="hygiene: zero Actions">
</p>

# half-stache.github.io

Sam's portfolio and public hub. Static site built with [Astro](https://astro.build) and published to GitHub Pages at [half-stache.github.io](https://half-stache.github.io).

## Run locally

Requires Node 22 (see `.nvmrc`).

```bash
npm install
npm run dev        # http://localhost:4321
npm run build      # static output in dist/
npm run preview    # serve dist/ locally
npm run check      # type-check .astro and .ts files
npm run check:seo  # after a build: headings, alt text, JSON-LD, llms files
```

## Add or edit a project

Projects live in `src/data/projects.ts`, one object each, carrying title, kind, status, one-line summary, links, note, up to three short facts for the "more" panel, and image stems. Place screenshots in `src/assets/work/` as WebP (around 1600 px wide for desktop, 800 px for phone) and reference them by file stem.

The Work line, Music paragraph, and How I work section live in `src/data/home.ts`. Site-wide facts (name, company, email, description) live in `src/data/site.ts`.

Copy rules. No em dashes, no bragging, specific numbers, honest status. Keep unfinished work off the site.

## Search and AI indexing

The home page emits JSON-LD (`ProfilePage` linking the person, company, site, and apps), marks profile links with `rel="me"`, and serves a short summary at `public/llms.txt`. `src/pages/llms-full.txt.ts` builds `/llms-full.txt` from the data files at compile time, so you do not edit it by hand. `npm run check:seo` checks all of these against `dist/`.

## The mark

`src/components/Mark.astro` draws the half-stache mark (red left, paper right, dark outline). `public/favicon.svg` and `public/media/mark.svg` hold standalone copies of the same path. Keep the mark unflipped and unrecolored. If you swap in a traced mustache, update the `d` path in all three files.

## Deploy

GitHub Pages serves the root of `main` with no GitHub Actions.

```bash
npm run publish   # builds, copies dist/ to the repo root, writes .nojekyll
git add -A && git commit -m "Publish" && git push origin main
```

`index.html`, `404.html`, `_astro/`, `brand/`, `media/`, `favicon.svg`, `llms.txt`, `robots.txt`, and the sitemaps at the root are build output. Edit the source files and publish again instead of editing output by hand.

## LavaRise privacy policy

`public/privacy.html` serves unchanged at `/privacy.html`. The App Store listing links to it, so do not move or rename it.

## Project pages and share images

Each entry in `src/data/projects.ts` also generates `/work/<slug>/`. After a build, run `NODE_PATH=$(npm root -g) node scripts/og-images.cjs` to render per-project share images into `public/media/`. `npm run check:seo` verifies every generated page.

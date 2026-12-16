# Portfolio Site

Personal portfolio website hosted on GitHub Pages at `https://mtndoob.github.io`.

## Stack
- **Framework:** Astro (static output)
- **Styling:** Tailwind CSS
- **Package Manager:** npm (Node.js)
- **Hosting / CI:** GitHub Pages via GitHub Actions (`MtnDoob.github.io` repo)

## Site Structure & Plan
- **Home / About (`/`):** Short bio, skills overview, featured projects, and links to GitHub & LinkedIn.
- **Projects (`/projects`):** Showcase of projects with descriptions, tech tags, repo links, and live demos (backed by Astro Content Collections).
- **Experience / Resume (`/experience`):** Work history, education, and downloadable PDF resume link.
- **Blog / Writing (`/blog`):** Markdown/MDX posts managed via Astro Content Collections.
- **Contact (`/contact`):** Email/social links and optional static-friendly contact form (e.g., Formspree or `mailto:`).

## Design & Theme
- Minimal, clean layout with strong typography and responsive mobile-first design.
- Light and dark mode toggle (respecting system preference by default, persisted in `localStorage`).

## Commands
- `npm install` — install dependencies
- `npm run dev` — start local dev server (`http://localhost:4321`)
- `npm run build` — build static site to `dist/`
- `npm run preview` — preview production build locally

## Conventions
- Use Astro Content Collections (`src/content/`) for structured data like projects and blog posts.
- Keep components small and reusable in `src/components/`, shared page shells in `src/layouts/`, and routes in `src/pages/`.
- Prefer zero-JS Astro components by default; only add client-side scripts where needed (e.g., theme toggle, mobile menu).
- Keep `astro.config.mjs` configured with `site: 'https://mtndoob.github.io'` (no `base` path needed for a user site).

## Don't
- Add new dependencies without asking
- Commit `node_modules/` or `dist/`
- Use heavy client-side frameworks unless explicitly needed

## Links
- https://github.com/MtnDoob
- https://www.linkedin.com/in/duyanh-dang/

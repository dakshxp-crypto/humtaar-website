# Humtaar — Landing Page

Performance-focused marketing site built with [Astro](https://astro.build).

## Commands

| Command           | Action                                      |
| ----------------- | ------------------------------------------- |
| `npm install`     | Install dependencies                        |
| `npm run dev`     | Start the local dev server with hot-reload  |
| `npm run build`   | Build the production site to `./dist/`      |
| `npm run preview` | Preview the production build locally        |

## Structure

- `src/pages/` — routes (each `.astro` file is a page)
- `src/assets/images/` — source images, optimized at build via `astro:assets`
- `public/videos/`, `public/fonts/` — large/static files served as-is
- `DESIGN_SYSTEM.md` — colors, type, spacing, motion, components, voice

# Humtaar — Design System

The single source of truth for how the site looks, moves, and sounds.
We'll fill these sections in together as the site comes together.

## Colors

| Token           | Value              | Usage                          |
| --------------- | ------------------ | ------------------------------ |
| `--color-bg`    | `#FDF6D5`          | Site background (warm cream)   |
| `--color-ink`   | `#000000`          | Headings, primary text         |
| `--color-green` | `#0D744B`          | Brand green, accents, CTA      |
| `--color-body`  | `rgba(0,0,0,0.5)`  | Body copy (black @ 50%)        |

_More TBD — semantic colors (success/warning/error), hover states, dark mode if any._

## Typography

| Role     | Family                          | Notes                                  |
| -------- | ------------------------------- | -------------------------------------- |
| Headings | **MADE Gentle** (`--font-heading`) | Self-hosted, `public/fonts/MADEGentle.otf` |
| Body/UI  | **Poppins** (`--font-body`)     | Google Fonts (400/500/600/700)         |

Hero title scale: `clamp(2.75rem, 7vw, 5.5rem)`, line-height ~1.0.

_More TBD — full type scale, weights per role._

## Spacing & Layout

_TBD — spacing scale, grid, container widths, and breakpoints._

## Motion / Animation

Scroll-driven sections use a **pinned stage** pattern: a tall outer wrapper (e.g. `420vh`)
with an inner `position: sticky; height: 100vh` layer. A scroll listener computes a
`0→1` progress value and drives opacity/transform directly (rAF-throttled), so nothing
auto-plays — reduced-motion is respected by default.

- **Intro/STUCK** (`IntroScroll.astro`): hero fades out in place → radial gradient fades in → "STUCK" scene appears → falling figure translates top→bottom with scroll.
- **3 steps** (`Steps.astro`): heading fades up, then cards enter right→left and stick (desktop); on mobile cards swap in/out one at a time.
- **Pre-footer CTA** (`Cta.astro`): mountain background and text scroll at different rates (parallax), driven by the section's position vs. viewport centre. Disabled under reduced-motion.
- Radial gradient (STUCK bg): `radial-gradient(circle at 50% 42%, #1A7D4A, #136139 72%)`.
- Hover transitions: `0.2–0.25s ease`.

## Components

- **Button** (`.btn`) — gradient pill `#0F673B → #137544`, white Poppins 600, hover lift.
- **Step card** (`Steps.astro`) — faded numeral, contained image, bold title, muted desc.
- **FAQ accordion** (`Faq.astro`) — native `<details>/<summary>`, chevron rotates when open, first item open by default.

## Voice & Tone

_TBD — how we write: personality, do's and don'ts, example phrasings._

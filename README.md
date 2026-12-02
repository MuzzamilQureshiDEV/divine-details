# Divine Details LLC: Kitchen & Bath Design (DFW)

A single-page landing site for Divine Details LLC, built as one dependency-free file: `index.html` (HTML + CSS + vanilla JS).

## Editing the theme
All colors, fonts, radii, shadows and spacing are CSS variables at the top of `index.html` (`:root { ... }`):

| Token | Value | Use |
|---|---|---|
| `--plum` | `#401A56` | Headings, primary buttons, footer |
| `--aubergine` | `#2A1039` | Dark sections, hero overlay |
| `--lilac` | `#E9E1EF` | Section backgrounds, cards |
| `--ivory` | `#FAF7F2` | Page background |
| `--gold` | `#C8A96A` | Lines, icons, accents on dark backgrounds |
| `--gold-deep` | `#7F6327` | Gold-toned *text* on light backgrounds (meets WCAG AA) |
| `--font-serif` / `--font-sans` | Cormorant Garamond / Inter | Headings / body |

## Brand assets (`assets/`)
- `logo-full.png` / `logo-full-light.png`: stacked logo, transparent, for light and dark backgrounds
- `logo-mark.png` / `logo-mark-light.png`: the D monogram used in the header
- `favicon-64.png`, `apple-touch-icon.png`: browser and home-screen icons
- `heather-dae.webp`: About section portrait

## Before launch: replace the placeholders
Search `index.html` for `PLACEHOLDER` and `[Client`:
- **Photos**: all images are Unsplash placeholders. Swap in real project photos (WebP, ~1600px wide).
- **Before/After**: both sides currently use one photo with a "dated" filter. Use a real matching before/after pair and remove the CSS filter on `.ba .before img`.
- **Testimonials**: three `[Client testimonial here]` slots.
- **Affiliation logos**: typographic wordmarks; replace them with official monochrome SVG logos where usage is permitted.
- **Instagram strip**: static tiles linking to @divine_detailsllc; swap the images or embed a feed widget.

## Consultation form
With no backend configured, the form validates the input and opens the visitor's email app pre-filled to heather@divinedetailsllc.com.
To collect submissions directly, set `data-endpoint` on `<form id="consult-form">` to a form service URL (Formspree, Basin, Getform or your own API). The form then POSTs the data as JSON and shows a thank-you message.

## Domain
The canonical URL, Open Graph URL and JSON-LD `url` assume `https://divinedetailsllc.com/`. Update them if the site lives elsewhere.

## Deploy
It's a static site: host it on GitHub Pages (Settings → Pages → Deploy from branch → `main` / root), Netlify, Vercel or any web host.

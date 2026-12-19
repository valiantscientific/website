# Valiant Scientific Website

Static website for [Valiant Scientific](https://www.valiantscientific.com/) — predictive transport, reaction, and binding models for biomedical, chemical, and catalytic systems.

## Project Structure

```text
.
├── index.html             # Main landing page (hero, applications, expertise, approach, CTA)
├── contact.html           # Contact hub linking to sales, support, and partnership forms
├── contact/
│   ├── sales.html         # Sales enquiry form
│   ├── support.html       # Technical support enquiry form
│   └── partner.html       # Partnership & business development form
├── analytics.html         # Password-protected local visitor analytics dashboard (noindex)
├── css/
│   └── styles.css         # Site stylesheet (custom brand styles at bottom of file)
├── js/
│   └── nav.js             # Mobile navigation drawer toggle and keyboard handling
└── img/
    ├── logo.svg           # Production vector-outlined wordmark ("Valiant / scientific")
    ├── favicon.svg        # Compact vector badge icon ("Val / sci")
    ├── new_logo_draft.svg # Source Inkscape logo design draft
    └── microfluidic.jpg   # Modular microfluidics hero illustration (1344 × 756)
```

## Brand & Styling

Custom site styles live at the bottom of `css/styles.css` under `Valiant Scientific site styles` and load after Bootstrap 5.3.8.

- **Logo & Favicon**: `img/logo.svg` and `img/favicon.svg` contain pure SVG `<path>` outlines derived from `Cascadia Mono` so the wordmark renders identically across all platforms without relying on installed system fonts.
- **Color Palette** (`:root` tokens in `css/styles.css`):
  - Primary Brand Green: `#217844` (`--vs-brand`), Dark `#165430`, Darker `#0f3820`
  - Warm Sand / Copper Accents: `#e9c6af` (`--vs-sand`), `#deaa87` (`--vs-copper`), Dark `#9c5b31`
  - Domain Card Accents: Biomedical `#217844`, Chemical `#b36636`, Catalytic `#236e72`
  - Surfaces & Ink: `#ffffff`, `#f7f8f5` (`--vs-surface`), `#eef4f0` (`--vs-panel`), `#12291c` (`--vs-ink`)
- **Typography** (loaded via Google Fonts):
  - Display headings: `Space Grotesk` (`--vs-font-display`)
  - Body & UI copy: `IBM Plex Sans` (`--vs-font-body`)
  - Technical labels, tags, eyebrows, & metrics: `Cascadia Mono` (`--vs-font-mono`)

## Local Preview

No build step is required. Serve the repository root with any static HTTP server:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000/` in a browser.

## Forms & Analytics

- **Contact forms** (`contact/sales.html`, `contact/support.html`, `contact/partner.html`) submit asynchronously via [Formspree](https://formspree.io/) with client-side validation.
- **Analytics** (`analytics.html`) visualizes session visits recorded in browser `localStorage` (using `ipapi.co` for coarse geolocation) with Chart.js and a SHA-256 password gate stored locally.

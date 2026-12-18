# Apple Landing Page Clone

A responsive frontend clone of Apple's landing page built with **HTML5**, **Bootstrap 5**, and minimal custom **CSS3**—with zero custom JavaScript.

## Features

- Sticky frosted navigation bar with animated mobile hamburger dropdown
- Full-viewport hero sections (`Last-minute gifts`, `iPhone`, `AirPods Pro 3`)
- Responsive 2-column product promo grid (`iPad`, `Apple Watch Series 12`, `HomeView`, `MacBook Neo`, `Apple Upgrade`, `Apple Card`)
- Fluid CSS `background-image` (`background-size: cover`) product visuals with matching aspect ratios
- Desktop 5-column footer that collapses into a smooth mobile accordion powered by Bootstrap 5
- Balanced two-row mobile subtitles and single-row CTA buttons

## Tech Stack

- HTML5
- Bootstrap 5.3 (layout, grid, utilities, navbar collapse, footer accordion)
- Custom CSS3 (`styles.css`)

## Project Structure

```text
index.html                  # Page markup (Bootstrap 5 + HTML5)
styles.css                  # Custom Apple typography, colors, spacing & background images
assets/
  apple/                    # Product PNG images
```

## Quick Start

Double-click `index.html` to open it directly in any browser—or serve the folder with VS Code Live Server, GitHub Pages, or any static host. All paths are relative (`./styles.css` and `./assets/apple/...`), so it works everywhere with no build step required.

## Customization

- **Text & navigation:** Edit headings, subtitles, buttons, and footer links in `index.html`.
- **Colors, spacing & fonts:** Update `.surface-light`, `.surface-alt`, `.apple-btn-primary`, and `.gap-12` / `.px-12` / `.g-12` in `styles.css`.
- **Product images:** Replace PNGs inside `assets/apple/` or update the `.img-*` classes in `styles.css`.
- **Enable link navigation:** Add `href="https://..."` to any `<a>` tag in `index.html`.
- **Footer arrow direction:** Inside `.toggle-icon`, use `M2 4l4 4 4-4` (downward) or `M2 8l4-4 4 4` (upward).

## Disclaimer

This project is an educational frontend clone and is not affiliated with or endorsed by Apple Inc.
# apple-landing-page-clone

# SVG Showcase

A dark-themed interactive gallery demonstrating core **SVG** features using only vanilla HTML + CSS + SMIL animations (no JavaScript).

## What’s inside

- Basic shapes (`<circle>`, `<rect>`, `<line>`, `<text>`)
- Polygons & simple paths
- Quadratic & cubic Bézier curves
- SMIL animations:
  - translation (moving circle)
  - color transitions
  - scale transform
  - opacity fade
  - line drawing (dashoffset)
- Linear & radial gradients
- Two animated hearts (pulsing opacity + cycling gradient)

## Tech

- Pure HTML + SVG + CSS
- SMIL animations (still supported in most modern browsers)
- Fonts: Syne (headings), DM Mono (body)
- Dark cyber-ish aesthetic with purple accent

## View

Just open `index.html` in any modern browser.

No build step. No dependencies. No JavaScript.

## Why?

Quick reference / playground for:

- Designers learning SVG syntax
- Developers refreshing SMIL animation patterns
- Anyone who misses the days when you could animate SVGs declaratively

## Browser support note (2025–2026)

SMIL animations are deprecated in Chrome since ~2020–2022.  
Most animations still work in **Firefox**, **Safari**, and many **Edge** versions.  
For production use today → consider CSS animations or GSAP / WAAPI instead.

Made with ❤️ & `<animate>` in 2026
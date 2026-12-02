# Accessible portfolio

Multi-page portfolio in semantic HTML5 targeting WCAG 2.2 AA and 100 on Lighthouse Accessibility and SEO.


## Audit
Serve the folder (`npx serve .`), then run Lighthouse in Chrome DevTools. Also test with the Tab key and a screen reader.

## Design system (CSS3)
- Mobile-first: base styles are for phones; `min-width` queries at 40em (tablet), 48em (full nav) and 64em (desktop).
- Grid: page shell (`body`), cards, bento skills, about-page story and contact form. Flexbox: header, nav, footer, buttons.
- Theme: custom properties in `:root`, redefined under `prefers-color-scheme: dark`.
- Motion is disabled automatically with `prefers-reduced-motion: reduce`.

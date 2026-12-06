# Preview Mode pages

Live: `https://quynhnguyenepi.github.io/minishop/preview/` · Snippet project `4868003032989696` (Production) · Built for CJS-8228 (Preview Mode, React preview bundle).

Every page is a copy of the shop home `index.html` (same content and selectors: `[data-qa="promo-bar"]`, `[data-qa="hero-title"]` "Gear up for the trail", `[data-qa="hero-sub"]`, `[data-qa="hero-cta"]` "Shop new arrivals", featured grid, recs, newsletter) with relative links one folder up (`../`), plus exactly one difference. A CSP `<meta>` sits right after the viewport meta, before every script, so it applies to the snippet too. Fake data only.

| Key | Page | Difference from `index.html` |
|---|---|---|
| PV-CSP-NOEVAL | `pv-csp-noeval.html` | CSP `default-src 'self' https:; script-src 'self' 'unsafe-inline' https:; style-src 'self' 'unsafe-inline' https:; img-src * data: blob:; font-src * data:; connect-src *` (no `unsafe-eval`) |
| PV-CSP-NOSCRIPT-INLINE | `pv-csp-noscript-inline.html` | as PV-CSP-NOEVAL but `script-src 'self' https:` (no `unsafe-inline`, no `unsafe-eval`). The inline `segment` hook of the home page is removed, since this CSP would block it and its violation is not the preview's (`?segment=` has no effect on this page) |
| PV-CSP-NOSTYLE-INLINE | `pv-csp-nostyle-inline.html` | as PV-CSP-NOEVAL but `style-src 'self' https:` (no `unsafe-inline`) |
| PV-HOST-DIALOG | `pv-host-dialog.html` | in the hero: button `#open-host-dialog` opens `<dialog id="host-dialog">` with `showModal()` (close `#close-host-dialog`); button `#open-host-popover` opens `<div id="host-popover" popover>` |
| PV-HOST-CSS | `pv-host-css.html` | global CSS `* { font-family: "Times New Roman" !important; color: #0000FF !important } div, button { border: 3px dashed #FF00FF !important }` after `assets/style.css` |

Checked: 2026-12-06 with curl: every page answers HTTP 200 and holds the snippet `cdn.optimizely.com/js/4868003032989696.js` once. Not yet opened in a browser.

## Maintenance

Never edit a page: designs quote its content. A variant is a new file with a new key and a new row here.

# Task 2 — OrthoNow Consultation Landing Page

Single self-contained `index.html` — no frameworks, no build step, no server
required. Open the file directly in a browser.

## Lighthouse scores (local audit)

Audited with Lighthouse CLI against the file served locally (Chromium,
headless, mobile emulation defaults):

| Category | Score |
|---|---|
| Performance | 100 |
| Accessibility | 100 |
| Best Practices | 100 |
| SEO | 100 |

See `pagespeed-screenshot.png` for the report.

Two issues were caught and fixed during this audit, worth noting since they're
easy to miss:

- **CTA color contrast** — the initial coral (`#D94F2B`) button only hit a
  4.11:1 contrast ratio against white text at the rendered font size, just
  under the 4.5:1 WCAG AA threshold for text that size. Darkened to
  `#C2451F` (~5:1) to pass cleanly rather than relying on the "large bold
  text" 3:1 exception.
- **Missing favicon** — caused a 404 in the console, which trips Lighthouse's
  "Best Practices → no browser errors" audit. Fixed with an inline SVG data-URI
  favicon (zero extra network request, matches the page's own goniometer-arc
  mark).

## How to run

1. Open `index.html` in any browser — no dependencies.
2. To reproduce the Lighthouse run: serve the file locally
   (`python3 -m http.server 8000`) and run
   `lighthouse http://localhost:8000/index.html --view`.

Full write-up (design decisions, GTM event explanation, mobile/perf
rationale) is in the project's main README — see the top-level repo README
for the link, or the `README.md` originally delivered alongside this file.

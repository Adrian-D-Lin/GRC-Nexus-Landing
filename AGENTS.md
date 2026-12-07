# Yggdrasi GRC — Public Landing Page Repository

This repository hosts the official client-facing landing page and web collateral for **Yggdrasi GRC** (formerly GRC Nexus) (Adrish Holdings Pte Ltd, UEN: 202631108D).

## Deployment
- Deployed via GitHub Actions to GitHub Pages at: `https://adrian-d-lin.github.io/GRC-Nexus-Landing/`
- Zero-build client delivery: Root `index.html` serves as the live entry point. The workflow publishes only `index.html` and `public/`.
- Public copy must stay accurate: no real company names as example clients or gaps, no unmeasured speed or throughput figures, and no claim that results are deterministic. Enquiries use the verified contact link in `index.html`; do not invent addresses. Treat the broader GRC platform as future direction.
- Follow `BRAND.md` for the accepted digital palette and logo artwork.
- Main feature prototype lives on `https://github.com/Adrian-D-Lin/GRC` (branch: `cybrdeck`).

## Brand requirements for UI work
- Before changing the UI, read `BRAND-GUIDELINES.md` and `BRAND.md`; use the approved local assets and colour tokens in `public/assets/brand/` and check `public/assets/brand/version.txt`.
- Do not add colours, shades or tints without Adrian's explicit approval. Preserve the approved logo artwork and gradient. Test actual interaction states and supported themes; do not infer a new font while typography is deferred.
- The shared guidance and assets are distributed through versioned, reviewable brand updates. Do not edit synchronized files by hand or load private assets from a visitor's browser.

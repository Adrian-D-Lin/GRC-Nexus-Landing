# Yggdrasi GRC — landing page

The public landing page for **Yggdrasi**, introducing founder Adrian Lin,
RegObligation and the longer-term GRC platform vision.

**Live page:** https://adrian-d-lin.github.io/GRC-Nexus-Landing/

## What is deployed

`index.html` contains the page markup, application styles and script. It loads
the shared colour stylesheet from `public/assets/brand/`; there is no build step. The GitHub Pages workflow publishes `index.html` and the
`public/` folder only. Nothing else in this repository is served.

The page uses a direct email link for enquiries; it has no contact form or
backend. The former benchmark survey has been removed from this draft.
Before UI work, read `BRAND-GUIDELINES.md` and `BRAND.md`. Shared colours and logos are under `public/assets/brand/`; `version.txt` records the installed asset version. Typography is deferred.

The React/TanStack project in `src/` is not part of the deployed page.

## Run locally

```bash
python -m http.server 8000
```

Then open http://localhost:8000/.

## Company

Adrish Holdings Pte Ltd (UEN 202631108D). Roadmap descriptions are future
direction and should not be presented as capabilities already delivered.

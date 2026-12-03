# Yggdrasi GRC — landing page

The public landing page for **Yggdrasi GRC**, explainable, on-premise obligation
mapping for regulated financial institutions.

**Live page:** https://adrian-d-lin.github.io/GRC-Nexus-Landing/

## What is deployed

`index.html` is the whole page: markup, styles and script are inline, so there
is no build step. The GitHub Pages workflow publishes `index.html` and the
`public/` folder only. Nothing else in this repository is served.

The survey forms have no backend. On submit they open the visitor's email app
with their answers addressed to `CONTACT_EMAIL`, set near the top of the
script in `index.html`. That mailbox must exist before the page goes live.

The React/TanStack project in `src/` is not part of the deployed page.

## Run locally

```bash
python -m http.server 8000
```

Then open http://localhost:8000/.

## Company

Adrish Holdings Pte Ltd (UEN 202631108D). Yggdrasi GRC is a software analytics
and control mapping platform. It does not provide legal advice, statutory
certification or regulatory compliance endorsements.

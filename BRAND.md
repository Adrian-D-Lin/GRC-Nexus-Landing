# Yggdrasi digital brand reference

Working digital brand reference, agreed during the Yggdrasi brand development. Read `BRAND-GUIDELINES.md` before UI work. The current website is an initial application; validate actual combinations in context. Adrian confirmed the palette as approved: do not introduce additional colours, shades or tints without explicit approval.

## Identity

- Company: **Yggdrasi**.
- First product: **RegObligation**. A wider governance, risk and compliance platform is a future vision, not a claim of current delivery.
- Approved digital logos: `public/assets/brand/yggdrasi-light.svg` (navy tree and gold circuits, for light backgrounds) and `public/assets/brand/yggdrasi-dark.svg` (Soft Grey tree and navy circuits, for dark backgrounds). Both have transparent backgrounds. Preserve the artwork, including the subtle embedded identifying detail; do not recreate or recolour it ad hoc.
- The gold gradient is an accepted multi-stop shimmer, with a generally darker trunk and lighter roots. The shared colour tokens identify the accepted gold anchors; they are not the complete shimmer range. Gold fruit use the same gradient.

## Digital palette

The current approved named colours are in `public/assets/brand/tokens.css`; `BRAND-GUIDELINES.md` contains the shared usage rules. Check `public/assets/brand/version.txt` for the installed asset version. Do not maintain a second manual list of colour values here.

Status colours are primarily backgrounds; check the text colour on each actual fill and provide labels or other non-colour cues. Where a gold border meets an amber status, select a part of the gold range that is visibly distinct. Similar neutrals may blend; use boundaries when an interface needs separation.

Use Classic Navy on Soft Grey, or Soft Grey on Classic Navy, as the default body-text pair. Not every supporting colour meets normal-text contrast on every surface; test real combinations and interactive states.

The website offers a visitor-controlled light/dark switch. Dark is the default when no preference is saved. Light mode uses the navy-and-gold logo on light surfaces; dark mode uses the Soft Grey-and-navy logo on dark surfaces. Theme preferences are stored locally in the visitor's browser when storage is available.

## Scope and outstanding decisions

The detailed logo may be used at small sizes with loss of fine detail accepted; a simplified mark is deferred. Typography, data-visualisation colours and print-specific decisions are deferred. Print files and colour conversions require their own production review. Do not claim that an on-screen gold gradient is metallic ink.

## Site copy and release

Keep public claims accurate and distinguish planned capabilities from available functionality. Founder biography, contact destination and launch-readiness claims need Adrian's confirmation. The deployed site is the root `index.html` with assets under `public/`; see `AGENTS.md`.

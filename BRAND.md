# Yggdrasi digital brand reference

Working digital brand reference, agreed during the Yggdrasi brand development. Read `BRAND-GUIDELINES.md` before UI work. The current website is an initial application; validate actual combinations in context. Adrian confirmed the palette as approved: do not introduce additional colours, shades or tints without explicit approval.

## Identity

- Company: **Yggdrasi**.
- First product: **RegObligation**. A wider governance, risk and compliance platform is a future vision, not a claim of current delivery.
- Approved digital logos: `public/assets/brand/yggdrasi-light.svg` (navy tree and gold circuits, for light backgrounds) and `public/assets/brand/yggdrasi-dark.svg` (Soft Grey tree and navy circuits, for dark backgrounds). Both have transparent backgrounds. Preserve the artwork, including the subtle embedded identifying detail; do not recreate or recolour it ad hoc.
- The gold gradient is an accepted multi-stop shimmer, with a generally darker trunk and lighter roots. Goldenrod `#DAA520` and Vivid Gold `#EFBF04` are part of the range, not the complete set. Gold fruit use the same gradient.

## Digital palette

| Colour | Hex | Status |
| --- | --- | --- |
| Classic Navy | `#0B1D36` | Primary dark; light-theme body text |
| Soft Grey | `#ECEBE8` | Primary light; dark-theme body text |
| Deep Harbor | `#1C3555` | Supporting blue |
| Slate Blue | `#315274` | Supporting blue |
| Soft Steel | `#58718D` | Supporting blue |
| Clear Blue | `#3B6FA3` | Supporting blue |
| Pale Blue | `#BACBD9` | Supporting blue |
| Crow Feather | `#162229` | Supporting dark neutral |
| Nuts and Bolts | `#898A92` | Supporting neutral |
| Warp Drive | `#E9F2F2` | Supporting light neutral |
| Muted red / amber / green | `#A95F65` / `#A87938` / `#618272` | Status colours |
| Highlight red / amber / green | `#D73E4E` / `#C66C00` / `#00875D` | Status colours |

Status colours are primarily backgrounds; check the text colour on each actual fill and provide labels or other non-colour cues. Where a gold border meets an amber status, select a part of the gold range that is visibly distinct. Similar neutrals may blend; use boundaries when an interface needs separation.

Use Classic Navy on Soft Grey, or Soft Grey on Classic Navy, as the default body-text pair. Not every supporting colour meets normal-text contrast on every surface; test real combinations and interactive states.

The website offers a visitor-controlled light/dark switch. Dark is the default when no preference is saved. Light mode uses the navy-and-gold logo on light surfaces; dark mode uses the Soft Grey-and-navy logo on dark surfaces. Theme preferences are stored locally in the visitor's browser when storage is available.

## Scope and outstanding decisions

The detailed logo may be used at small sizes with loss of fine detail accepted; a simplified mark is deferred. Typography, data-visualisation colours and print-specific decisions are deferred. Print files and colour conversions require their own production review. Do not claim that an on-screen gold gradient is metallic ink.

## Site copy and release

Keep public claims accurate and distinguish planned capabilities from available functionality. Founder biography, contact destination and launch-readiness claims need Adrian's confirmation. The deployed site is the root `index.html` with assets under `public/`; see `AGENTS.md`.

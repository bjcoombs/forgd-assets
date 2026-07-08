# forgd-assets

Hosted brand assets for forgd's generated outputs - Google Slides/Docs, `.pptx`, `.docx`, and HTML. Referenced by **raw URL** from the brand tooling (`forgd-brand` / `forgd-brand-workspace` in `forgd-marketplace`), so files here are fetched **unauthenticated** by renderers like the Google Slides API - the repo must stay **public** for those URLs to resolve.

## Contents

| Path | What |
|------|------|
| `forgd-blue-logo.png` | Blue wordmark - use on light backgrounds |
| `forgd-white-logo.png` | White wordmark - use on dark backgrounds |
| `tokens.css` | Brand color + type tokens |
| `icons/chevron/` | Category-colored process-flow icons (see below) |

## Icon set (`icons/chevron/`)

Material Symbols rendered to PNG in the forgd category palette, for the chevron / process-flow deck components. Naming: `<icon>-<color>.png`.

- **Icons:** `target`, `checklist`, `build`, `videocam`, `trending_up`, `autorenew`
- **Colors:** `terracotta` `#C75B3A`, `sage` `#6B8A7A`, `steel` `#4A7AB5`, `brown` `#8B6F47`, `moss` `#5B9A6F` (category palette), plus `white` `#FFFFFF` for dark / active blocks
- **Size:** 192×192, transparent background

Example: `icons/chevron/target-terracotta.png`, `icons/chevron/build-white.png`.

## Raw URL pattern

```
https://raw.githubusercontent.com/<owner>/forgd-assets/main/<path>
```

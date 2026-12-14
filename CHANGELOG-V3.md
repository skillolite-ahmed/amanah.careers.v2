# Amanah Careers V3 — Action Kit refinement

Base: V2.1 flat project. Existing brand, five services, payment, founder and footer retained.

- Adopted the approved Document Focus layout: four compact tabs above the preview on desktop, two-by-two on mobile.
- Removed Replay and all individual page/document links. Every tab selection restarts its demonstration, including selecting the current tab.
- Replaced the two miniature original pages with the approved single-page condensed SVG adaptation of both original pages. This is a summary preview, not the original PDF.
- Rendered the supplied refined resume at 2142 × 2772 pixels, lossless WebP, with personal identifiers, employer and school names, locations and commercial amounts redacted. Retained the supplied document layout.
- Both mounted resume images must decode successfully before the normal 1.5-second reveal starts. The original remains underneath the refined image throughout. Failed loading leaves the available image or an explicit dark fallback state, rather than a blank white page.
- Removed fixed panel height and nested resume card, increased document width, condensed networking cards, and removed redundant contact labels.
- Made the existing white sticky header opaque to avoid content bleeding through.
- Added release marker `v3-action-kit` and updated `scripts/verify-update.mjs`.
- Older anonymised document assets are retained for compatibility; V3 does not reference them.

## Changed files
- `src/App.tsx`
- `src/index.css`
- `src/components/ActionKit.tsx`
- `src/components/action-kit/action-kit.css`
- `scripts/verify-update.mjs`
- `public/action-kit/original-condensed.svg` (new)
- `public/action-kit/structured-resume-v3.webp` (new)
- `CHANGELOG-V3.md`, `TEST-REPORT-V3.md`, `README-V3.md` (new)

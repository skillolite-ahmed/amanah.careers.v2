# Apply V3 to the existing V2.1 branch

Extract the changed-files ZIP into the repository root and replace matching paths. Do not upload the ZIP as a single file. If starting from main, use the complete flat project ZIP instead.

Run:

```sh
node scripts/verify-update.mjs
npm ci
npm run build
npm run lint
npm run preview
```

Expected source marker: `v3-action-kit`. In the rendered preview browser console, inspect `document.querySelector('main')?.dataset.amanahRelease`.

Before merging, verify all four tabs, automatic reactivation on clicking a tab, original-to-refined resume transition, mobile widths, no blank frame, and unchanged payment/CTA links. Review TEST-REPORT-V3.md for testing limitations. Confirm candidate consent and resume facts before publication.

The patch is for V2/V2.1; if your base is older, use the complete ZIP. Old anonymised assets are not used by V3 but are left in place to avoid deletions in the patch. No deployment is performed.

# V3 testing report

## Completed checks
- `node scripts/verify-update.mjs`: all eight source assertions passed.
- TypeScript transpileModule syntax diagnostics: all 20 active TS/TSX files, zero errors. This is NOT full type checking.
- Refined resume raster regenerated from supplied PDF, checked redacted PDF text for known identifiers before rendering, and inspected resulting image. Original condensed SVG uses the approved prototype content; no unredacted PDFs are packaged.
- Isolated Chromium test fixture used actual V3 CSS, actual image assets embedded as data URLs, and matching resume DOM structure; it did not mount the React application. The fixture manually sampled the production CSS animation at fixed times. Results below.
320px: no horizontal overflow, both assets decoded, nonblank samples at 0/500/700/850/1000/1200/1500ms, refined image 2142×2772
360px: no horizontal overflow, both assets decoded, nonblank samples at 0/500/700/850/1000/1200/1500ms, refined image 2142×2772
390px: no horizontal overflow, both assets decoded, nonblank samples at 0/500/700/850/1000/1200/1500ms, refined image 2142×2772
430px: no horizontal overflow, both assets decoded, nonblank samples at 0/500/700/850/1000/1200/1500ms, refined image 2142×2772
768px: no horizontal overflow, both assets decoded, nonblank samples at 0/500/700/850/1000/1200/1500ms, refined image 2142×2772
1024px: no horizontal overflow, both assets decoded, nonblank samples at 0/500/700/850/1000/1200/1500ms, refined image 2142×2772
1440px: no horizontal overflow, both assets decoded, nonblank samples at 0/500/700/850/1000/1200/1500ms, refined image 2142×2772
1920px: no horizontal overflow, both assets decoded, nonblank samples at 0/500/700/850/1000/1200/1500ms, refined image 2142×2772
Reduced motion: final image fully revealed in static final state

## Blocked or unverified
- `npm ci --offline`: dependencies not cached (Vite 8.3.6). Online `npm ci` also failed in this environment (npm exit handler error); dependencies not installed.
- `npm run build`: failed because `vite/client` and Node type definitions are unavailable. Full type checking and production bundling remain unverified.
- `npm run lint`: blocked because oxlint is not installed.
- Full React runtime, actual IntersectionObserver and tab event integration, failure-state integration, full website responsiveness and deployment preview are not certified. The isolated browser fixture verifies document rendering and CSS, not React integration.
- Candidate permission and factual differences between before/after documents remain to be confirmed before public publication. No ATS performance guarantee or independent commercial ATS test.
- No external forms submitted, no GitHub changes, no deployment.

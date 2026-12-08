# THE TALENT TEAM website source

This repository is being reconstructed from the currently published site.

## Important deployment warning

**Do not connect this repository to the existing production Netlify project or deploy it yet.** The current production site has 38 HTML pages and 18 deployed assets; a live crawl has verified 38 pages and 15 linked assets, leaving three assets unaccounted for. This repository currently contains the new Be.Tight privacy page only; it is not yet a complete mirror. A deploy from this partial repository would replace the existing site and break its other pages and assets.

Before linking or deploying:
1. Recover and verify all 38 existing pages and all 18 deployed assets.
2. Check every internal link and every referenced asset.
3. Review people imagery before republishing. The two-person karate image is ambiguous and must not be rehosted until the Founder clears it. Never publish family women's photos.
4. Add and test the privacy page and its security headers.
5. Only then connect this complete repository to the existing Netlify project and verify production.

The existing production deployment is a manual Netlify Drop deploy with no Git commit/branch recorded. Do not change DNS or create a second production site as a workaround.

## Current repository contents

- `privacy/index.html`: Be.Tight Privacy Policy source, not yet live on the company domain.
- `_headers`: strict response headers scoped only to `/privacy/*`; locally simulated, not production-tested.
- `_redirects`: canonical `/privacy/` route.
- `README.md`: this preservation and deployment warning.

The public URL `https://thetalentteam.in/privacy/` currently returns HTTP 404. The app must keep its in-app privacy fallback active until the published URL returns HTTP 200.

# Files

- [The OKF content bundle, schemas and loader](content-bundle.md) - How src/content/ doubles as an Open Knowledge Format v0.2 bundle and the site's source, how Zod schemas validate frontmatter, how the shared loader reads concepts, why resource is the URL source of truth, and what content:validate enforces.
- [Machine-readable surfaces, redirects and content negotiation](machine-readable-surfaces.md) - The agent-facing endpoints of psd401.ai (llms.txt, llms-full.txt, /okf, .md rewrites, Accept text/markdown negotiation, content.json, sitemap, feed, robots) and the permanent-URL redirect contract in next.config.js.
- [Open Adaptive District documents](open-adaptive-district.md)
- [Architecture overview](overview.md)
- [Site UI, design system, search and related content](site-ui.md)
- [Trust pages (about, contact, privacy)](trust-pages.md) - How the three trust pages (/about, /contact, /privacy) are built from one markdown source per page and served as HTML and as Accept text/markdown, plus the rule that the privacy text must change whenever data collection changes (root-layout Google Analytics and the Field Notes driver).

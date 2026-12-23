# Pratik Nakrani — AI solutions engineering studio

Static multi-page site with 25 indexable pages, no dependencies, and progressive web app assets.

## Deploy
Extract the ZIP and put the contents of the site folder in the root of your Git repository. In Vercel select Other, leave Build Command empty, and use the repository root as the output directory. Do not deploy as a SPA or add a catch-all rewrite. Canonical URLs assume https://pratik-nakrani.vercel.app. If using pratiknakrani.com instead, replace the base URL throughout HTML, sitemap.xml, robots.txt, llms.txt and docs before publishing, and redirect the alternate domain to the primary one. Preserve the trailing slash convention.

Local preview: run `python -m http.server 8080` from the website root and open http://localhost:8080/. Root-relative links require a server; double-clicking index.html is not a complete preview.

## Content verification
Existing metrics and experience dates are supplied by the old portfolio, not independently audited. Confirm availability, employer, contact details and all 61 historic project entries before publishing. Product pages are conservative summaries of user-reported products; live sites could not be reopened in the current session. Add genuine screenshots, architecture, challenges and results when confirmed. No invented testimonials, revenue figures, AI deployment claims or clinical claims. AI services are proposed offerings, not proof of completed enterprise deployments.

## Technical SEO / AEO / GEO
All primary pages contain static HTML and self-referencing canonical URLs, descriptive metadata, social cards, semantic headings and internal links. JSON-LD includes Person, WebSite, WebPage, BreadcrumbList, Service, Article and ProfilePage where appropriate; no fabricated FAQ rich-result eligibility. Visible FAQs and concise guide answers support human readers and search discovery. The keyword CSV is a strategic candidate map, not search-volume research. No duplicate location pages or keyword stuffing. llms.txt is optional machine-readable navigation, not a Google ranking factor. Google guidance: https://developers.google.com/search/docs/fundamentals/ai-optimization-guide

Robots allows search crawlers and OAI-SearchBot; GPTBot training crawl is explicitly disallowed by default as a privacy-conscious choice, independent of search eligibility. Change this only if desired. Reference: https://developers.openai.com/api/docs/bots

## Launch checklist
1. Verify canonical domain and public HTTPS; check redirects, real 404 status, robots and sitemap.
2. Verify Google Search Console ownership (existing verification tag preserved) and submit sitemap.xml; submit to Bing Webmaster Tools.
3. Validate JSON-LD with Schema Markup Validator and eligible rich results with Google Rich Results Test.
4. Run PageSpeed Insights, mobile usability and accessibility checks on deployed pages. Test service worker installation, offline navigation and update behavior on real devices. Bump the sw.js cache version whenever content changes.
5. Review privacy page if analytics, tracking or a backend is added. Inquiry form opens email; it does not submit to a server. Opportunity finder is rule-based, not an AI API.
6. Validate candidate keywords in Search Console / Keyword Planner or a reputable keyword tool; revise pages based on real demand. Build genuine case studies and external references, not doorway pages.

No rankings, AI citations, PWA install support on every browser or Lighthouse scores are guaranteed.

## Local QA
Static validation passed for 25 pages: unique canonicals, one H1 per page, parseable JSON-LD, sitemap matching canonical URLs, and resolvable local links/assets. Chromium rendering tests using inline copies of the shared CSS/JS passed desktop/mobile layout, theme toggle, project search and opportunity finder. Browser policy blocked HTTP navigation in this environment; actual cross-page navigation, theme persistence, service worker lifecycle and offline install remain to be verified after deployment. The screenshots are local render previews. Old home fragment links are mapped to relevant new pages by JavaScript.

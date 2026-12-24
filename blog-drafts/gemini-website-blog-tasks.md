# Task for Gemini: H2OFIX blog on h2ofix.in

Attach with this file: h2ofix-5-blog-posts.md and h2ofix-blog-calendar-2027.csv. Ask me for the repo and host before writing code.

## Rules
- H2OFIX is a solution provider, never the manufacturer. Tagline: "We Don't Sell — We Solve".
- Colours: navy, orange, electric blue. Fonts: Space Grotesk + Inter.
- Do not invent facts, prices, reviews or ratings. Do not change post text.
- Phone/WhatsApp: +91 99454 29988. No secrets in browser code.

## Work, in order
0. Fix the live site: https://h2ofix.in showed a 404 page on 24 Dec 2026. Check deployment, DNS and SSL.
1. Build /blog (list) and /blog/{slug} from Markdown front matter. Static HTML, not client-only rendering.
2. Publish only posts marked status: approved. The 5 posts are drafts.
3. Crawl: XML sitemap, robots.txt that blocks no public page, canonical URLs, submit sitemap in Search Console.
4. Core Web Vitals: LCP <= 2.5s, INP <= 200ms, CLS <= 0.1. Set image sizes; compress images.
5. Mobile first: test at 360px width.
6. Redirects: 301 for moved pages, custom 404, no broken links.
7. JSON-LD: LocalBusiness (site), Article and FAQPage (posts). Product only with real, current data.
8. AEO: question as H1, short answer directly below, FAQ at the end.
9. GEO: clear business name, address, phone and service area, the same on every page.
10. Each post: Open Graph tags matching the social caption title and short answer.
11. Call, WhatsApp and booking buttons on each post.

## Do not build yet
Automated daily publishing. It starts after the site is live and the founder approves.

## Report back
For each item: done / not done, proof (URL or Lighthouse result), open questions.

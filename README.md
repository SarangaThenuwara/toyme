# Intimate Wellness — Updated (SSG, sitemap, product pages)

This repository is the updated codebase for the Intimate Wellness storefront. Changes included in this update:

- Product data centralized in data/products.js
- Product detail pages implemented with getStaticPaths/getStaticProps (SSG/ISR)
- Sitemap generator script (scripts/generate-sitemap.js) writes public/sitemap.xml
- robots.txt and _headers security headers added
- StructuredData component enhanced to render product JSON-LD for product pages
- package.json scripts include build:pages and generate:sitemap (run sitemap before building)
- GitHub Actions workflow runs generate:sitemap and builds (useful for CI validation)
- Keep using Cloudflare Pages build: set Build command to:
  npm run build:pages
  or if you want sitemap generated automatically before build:
  npm run build:pages:with-sitemap
  (Or set build command in Pages to: npm run generate:sitemap && npm run build:pages)

Deploy notes
- Cloudflare Pages:
  - Connect repo to Pages.
  - Set Build command: npm run generate:sitemap && npm run build:pages
  - Output directory: output
  - Set env var NEXT_PUBLIC_SITE_URL=https://toyme.pages.dev
- If you used Pages dashboard earlier to deploy, re-deploy or push to main to trigger a new build.

Next recommended steps
- Integrate an adult-capable payment gateway and implement the server-side checkout flow.
- Add Stage B age verification for checkout with an identity provider (Persona, Yoti, Onfido).
- Migrate product data to a CMS for easier updates (Sanity, Contentful, Strapi).
- Add OG images per product (dynamic or static) for better social previews.

Local testing
1. npm install
2. npm run dev
3. Open http://localhost:3000

If you want I can:
- Create the Cloudflare Pages build configuration snippet you can paste into the Pages UI
- Wire a sandbox payment flow and the checkout API route (need sandbox creds)
- Add dynamic OG generation or integrate an image CDN

Tell me which one you want next and I'll prepare the code.
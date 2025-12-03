# Immediate Implementation Tasks — Actionable Items

Top-priority tasks (do first)
1. Age gating (Stage A)
   - Implement modal that blocks site navigation and hides explicit imagery until user confirms age.
   - Store session flag; do not persist sensitive info to localStorage for long-term unless required.

2. Content gating for images
   - Replace explicit product images on listing pages with silhouettes/neutral placeholders.
   - Only load high-resolution explicit images after Stage A (and optionally after Stage B for product detail pages).

3. Legal pages
   - Draft and publish: Terms of Service, Privacy Policy, Age Verification Policy, Shipping & Returns.
   - Add footer links.

4. Payment strategy
   - Decide payment provider and begin underwriting process (start KYC and prepare business docs).
   - Integrate gateway sandbox and hosted payment flow (tokenization) — do NOT collect raw card data.

5. SSR/SSG migration (for SEO/AEO)
   - Migrate product pages to Next.js static generation or server rendering.
   - Add Seo + StructuredData per product.

6. Discreet shipping options
   - Add UI and fulfillment logic to offer neutral packaging and option for signature or pickup.

7. Provider checks
   - Confirm AUP of hosting, CDN, email provider, and analytics providers.

Secondary tasks (after launch)
- Implement Stage B age verification for checkout.
- Build FAQ & educational content hub (AEO).
- Implement review & moderation flow.
- Implement site-wide sitemap.xml and submit to search engines.
- Set up server-side tagging for analytics & ad platforms (if used).

Deliverables I can produce for you
- Age-gate + content-gating code (React/Next.js) integrated into your existing app.
- Next.js migration checklist & starter files (pages/[product].js with getStaticProps).
- Payment integration example with a sample adult-friendly gateway (sandbox example).
- Draft templates: Terms/Privacy/Age Policy + email templates for discreet shipping.
- Sitemap.xml generator script and robots.txt example.

Tell me which deliverable you want me to start implementing now.
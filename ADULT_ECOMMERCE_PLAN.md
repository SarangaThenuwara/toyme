# Adult / Intimate Products — Technical, Legal & Business Plan

Summary
- Goal: build a fully capable e-commerce storefront for adult products (sex toys, lingerie, etc.) that is high-converting, SEO/AEO-friendly, privacy-first, compliant with regulations, and delivers a cinematic first impression while protecting minors and respecting platform/provider policies.
- This document covers technical architecture, legal/compliance requirements, payment & merchant options, age verification, fulfillment & shipping, marketing constraints, SEO/AEO tips, content strategy, and an implementation roadmap.

1) High-level principles
- Always gate explicit content: do not show explicit product images or explicit marketing content before a robust age-verification step (age-gate + stronger verification for checkout).
- Minimize PII collection and only keep what is necessary for fulfillment and compliance.
- Use server-side rendering (SSR) or static generation (SSG) for product pages to maximize SEO/AEO. Next.js (or similar) is strongly recommended.
- Treat privacy, discreet shipping and secure payment as core UX features — advertise them clearly.
- Build with accessibility (A11y) and reduced-motion preferences in mind to improve AEO and overall UX.

2) Legal / Compliance (core, consult counsel)
- Age requirement:
  - Ensure customers are legally allowed to purchase adult products in their jurisdiction (commonly 18+, some places 21+). You must implement age-verification and document your policy.
  - Keep a placed-order audit log: timestamp, anonymized order id, whether advanced age-check passed (be careful with storing ID images — see privacy).
- Terms & Policies:
  - Draft Age Verification Policy, Terms of Service, Privacy Policy, Refund/Return Policy, Shipping & Discreet Packaging Policy.
  - Include explicit statements about "not for minors" and any local jurisdiction restrictions.
- Data protection:
  - GDPR: provide data subject rights and lawful basis for processing. Provide a cookie/privacy banner.
  - CCPA/CPRA: comply for California residents.
  - Do NOT allow minors; do not market to minors.
- Payment & record-keeping:
  - Some processors require additional documentation for adult merchants (KYC for owner, business license, site screenshots).
- Restrictions by country/state:
  - Some countries ban sale/import of certain items (vibrators, etc.). If you ship internationally, document customs/regulatory risks and set per-country rules (or disable shipping to restricted countries).
- Advertising law & content:
  - Avoid false claims (medical/therapeutic claims) unless substantiated.
  - If selling medical-grade devices, ensure compliance with medical device regulation if required.

3) Age verification (recommended approach)
- Two-stage gating:
  - Stage A (Entry): Lightweight age-gate modal “You must be 18+ to enter” — blocks explicit images & prevents navigation until accepted.
  - Stage B (Checkout / High-risk actions): Strong identity verification for higher-risk items or where required — integrate a 3rd-party ID/age verification provider. Keep minimal metadata of verification (passed/failed, provider name, time) but avoid storing raw ID images unless secure and necessary.
- Providers to evaluate: Yoti, Veriff, Onfido, AgeChecked, Veratad, Persona.
- UX: show a neutral intro/hero before Stage A, only reveal explicit product images after Stage A (or optionally after Stage B for product detail pages).

4) Payment & merchant account options (adult-friendly)
- Many mainstream gateways limit adult content; check Acceptable Use Policies (AUP). Some providers known for adult merchant support:
  - CCBill — trusted adult merchant processor with high acceptance for adult goods and subscription billing.
  - SegPay — adult-friendly gateway supporting recurring billing.
  - Epoch — specializes in high-risk/adult payments (especially for subscription).
  - NMI (with an adult-friendly acquiring partner) — NMI is a gateway used by resellers who provide adult-friendly merchant accounts.
  - Authorize.Net / Stripe / Braintree — may work but often require explicit disclosure and are more commonly declined; contact sales to confirm, and expect extra underwriting.
- Recommendation:
  - Use an adult-specialized payments stack (CCBill / SegPay / Epoch) to reduce underwriting friction. For wider features (Stripe-like flows), consider using NMI + a high-risk acquiring partner or a payment aggregator that supports adult merchants.
  - Always support tokenized card storage (PCI scope reduction).
  - Ensure PCI-DSS compliance if you handle card data; prefer hosted checkout or Elements/tokenization to reduce scope.

5) Fulfillment & shipping
- Discreet packaging and billing:
  - Neutral outer packaging, neutral return addresses, discreet packing slip text.
  - Offer optional signature-on-delivery for higher-value orders (but consider privacy).
- Carriers:
  - USPS, UPS, DHL commonly ship adult goods; check for local restrictions. Use a fulfillment partner experienced in discreet adult fulfillment if you want to scale.
- Returns:
  - Many adult items cannot be returned for hygiene reasons — define rules clearly. Use sealed items policy and require unopened/unused returns (or offer store credit).
- International shipping:
  - Some countries prohibit certain products — disable shipping to restricted countries or mark as "ship-at-customer-risk." Include customs duties/costs.

6) Hosting, infrastructure & AUP considerations
- Hosting providers may have content restrictions; most mainstream clouds (AWS, DigitalOcean) permit adult content, but check specific service terms; some marketplaces / app platforms may restrict.
- Use a reputable CDN (Cloudflare, Fastly) for performance; check their policies (Cloudflare generally allows adult but has some content rules).
- Ensure TLS everywhere; use HSTS.

7) Marketing & platform restrictions
- Organic SEO: recommended and the most reliable channel for adult merchants.
- Paid ads: Google Ads and Facebook/Meta restrict many adult products. There are strict rules; adult content is often disallowed. Use:
  - Adult ad networks (TrafficJunky, ExoClick, Adnium)
  - Influencer/affiliates in the adult niche
  - Email marketing (see provider restrictions)
- Email/SMS providers: many mainstream ESPs have adult-content rules. Consider transactional-only providers (Amazon SES) or adult-friendly ESPs. Always verify AUP.
- Affiliate programs: partner with adult/sex-positive bloggers and creators.

8) SEO / AEO considerations for adult content
- Use Next.js SSR/SSG to return fully-rendered pages to search bots and answer engines.
- Schema: Provide Product, AggregateRating, FAQPage, BreadcrumbList, WebSite with SearchAction. For adult content, keep schema factual and avoid explicit language in title/meta that might be disallowed by platforms — but be clear (e.g., "Intimate Wellness – Adult Wellness Massagers & Lingerie").
- Focus on wellness/education content: long-form guides, "Material & Safety", "How to choose", "Product care", "Size guides" — these are AEO-friendly and often return rich snippet/answer box traffic.
- Translate & localize: use hreflang for multi-language sites; create local landing pages for countries where you ship.
- OG/Twitter cards: generate per-product images; avoid pornographic imagery in OG images (platforms will block).
- Robots/sitemaps: generate sitemap.xml and submit to search engines; block sensitive endpoints.
- Ratings & reviews: implement verified reviews (Schema AggregateRating). Consider third-party review providers (Yotpo, Judge.me) — verify their policies for adult sites.

9) Content & imagery strategy
- Before age verification show neutral imagery / lifestyle / product silhouette; after age verification show full images.
- Produce educational copy that emphasizes safety/materials/body-safety, use-cases, and sizing.
- Image optimization: WebP/AVIF, srcset, lazy-loading. For SEO, provide descriptive alt text that is honest but not pornographic.
- Product categories & taxonomy: clear taxonomy (Vibrators → Internal/External; Lingerie → Size/Style; BDSM → Tools & Accessories) with facets for material, price, audience, features.

10) Moderation & marketplace considerations
- If you allow UGC (reviews, Q&A), add moderation workflows (automated & manual).
- Detect and disallow user-submitted images with minors or illegal content.
- Maintain an automated profanity filter and manual review for flagged content.

11) Analytics, privacy & tracking
- GA4 + server-side tagging recommended to reduce client-side tracking but respect privacy. Offer cookie consent and opt-out.
- Keep minimal PII in analytics (no raw IDs).
- Consider privacy-preserving analytics (Plausible, Fathom) if users value privacy.

12) Security
- PCI DSS, 2FA for admin accounts, rate limiting, inventory/data backups.
- Protect admin/storefront with fraud detection (MaxMind, Riskified, Sift) when scaling.

13) Implementation roadmap (priority)
Phase 0 — Essentials (week 0–2)
- Choose hosting and payment provider (adult-capable).
- Add Age-Gate (Stage A) for the whole site, block explicit media until accepted.
- Implement Next.js (or enable SSR/SSG) for product pages and add Seo & StructuredData.
- Add privacy, TOS, age policy, and cookie banner.

Phase 1 — Checkout + compliance (week 2–6)
- Integrate adult-friendly payment gateway & tokenization.
- Add Stage B age verification for checkout or high-risk purchases (3rd-party provider).
- Implement discreet shipping options, shipping restrictions per-country, returns policy.
- Implement order logging + minimal verification records.

Phase 2 — Growth, UX & ops (week 6–12)
- Implement cinematic hero, cinematic intro, deferred explicit media load, product detail pages.
- Build FAQ & education hub (AEO), product-care guides, blog.
- Integrate reviews, syndicated content, affiliate program.
- Set up analytics, server-side tagging, and conversion tracking.

Phase 3 — Scale (ongoing)
- Fraud detection, multi-warehouse shipping, advanced personalization, subscription models.
- International tax handling (VAT/GST), marketplace expansion.

14) Quick risk checklist
- Confirm payment gateway AUP and get underwriting approval BEFORE launching marketing spend.
- Verify hosting/CDN AUP for adult content.
- Ensure shipping carriers accept your physical goods into target countries.
- Legal counsel review (age verification, consumer protection, tax).

15) Quick vendor shortlist (to evaluate)
- Age verification: Yoti, Onfido, Veriff, AgeChecked, Persona
- Payments (adult-friendly): CCBill, SegPay, Epoch, NMI (with adult acquiring partner)
- Hosting/CDN: DigitalOcean, AWS, Fastly, Cloudflare (check AUP)
- Fulfillment/3PL: ShipStation (integrates with many carriers), adult-experienced 3PLs (search for “discreet fulfillment adult industry”)
- Reviews: Judge.me (check policy), Bazaarvoice (enterprise)
- Analytics: GA4 (server-side), Plausible (privacy-first)

--- End of plan
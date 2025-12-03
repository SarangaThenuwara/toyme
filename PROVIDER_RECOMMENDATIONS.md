# Provider Recommendations & Notes

Payment gateways (adult-friendly)
- CCBill — strong reputation for adult merchants, supports one-off and recurring billing. Good merchant support and chargeback tools.
- SegPay — adult-focused gateway with subscription support.
- Epoch — adult-friendly payments, often used for subscriptions and micropayments.
- NMI — gateway used by resellers; pair with an adult-friendly acquiring bank.
- Stripe / Braintree / PayPal — may be possible but require pre-approval and have stricter underwriting; expect denials from some banks.

Age verification / identity
- Yoti — privacy-focused age verification.
- Veriff / Onfido — stronger ID verification (photo ID), more friction but higher assurance.
- AgeChecked — focused on age verification flows.
- Persona — flexible verification workflows and webhooks.

Hosting & CDN
- DigitalOcean / AWS / Vultr — generally acceptable for adult content; check terms and TOS.
- Cloudflare — allowed but review its content policy if you rely on certain features.
- Use a regional CDN and image optimization.

Email & transactional
- Amazon SES — generally flexible, inexpensive; check policy.
- Mailgun / Postmark — may allow transactional adult content but check AUP.
- Avoid Mailchimp/HubSpot for adult marketing until confirmed.

Fulfillment & logistics
- ShipStation — integrates to many carriers; can handle neutral packing instructions.
- Consider specialized adult 3PLs for privacy/discreet fulfillment — search for "adult industry fulfillment" vendors.

Ad networks & affiliates
- Adult networks: TrafficJunky, ExoClick, Adnium.
- Use SEO, affiliates, influencers and adult-friendly networks for paid acquisition.

Analytics & privacy
- Server-side GA4 tagging (reduce client-side PII).
- Plausible / Fathom for privacy-first reporting.

Note: Always read Acceptable Use Policy (AUP) / Terms of Service before integrating a provider — adult content policies change and may be ambiguous; you may need to contact sales to confirm acceptance.
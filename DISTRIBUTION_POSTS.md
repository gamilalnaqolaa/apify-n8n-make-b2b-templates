# Launch & Distribution Copy (One-Time 10-Minute Distribution Play)

Post these once to drive compounding organic traffic and recurring scheduled API runs to your 3 `gamil-labs` Apify Actors.

---

## 1. n8n Community Workflow Template Submission (`https://n8n.io/workflows`)
- **Title:** Automated B2B Agency Lead Machine: Audit Websites, Enrich Hiring/Ad Signals & Draft Cold Emails
- **Short Summary:** Turns any list of business websites into outreach-ready Gmail drafts by scoring website redesign gaps (HTTPS, mobile, forms, stale CMS), filtering for verified business emails, and adding live hiring/ad-pixel buying signals via lightweight Pay-Per-Event Apify Actors.
- **Upload file:** `n8n/b2b-agency-lead-machine.json`
- *(Submit `n8n/saas-competitor-pricing-alert.json` as a second free template: **"Weekly SaaS Competitor Pricing Change Monitor with SHA-256 Hash Alerts"**!)*

---

## 2. Apify Discord `#showcase` Post
> Shipped a 3-Actor lightweight B2B enrichment suite (`gamil-labs`, pure async Python on 256 MB RAM, Pay-Per-Event) + free n8n & Make.com blueprints that chain them together:
>
> 1. **Website Lead Enricher & Redesign Auditor** (`$8/1k`): ranked emails (filters placeholder/junk), phones, WhatsApp, CMS, HTTPS/mobile/form audit + 0-100 Redesign Opportunity Score -> https://apify.com/gamil-labs/website-lead-enricher-auditor
> 2. **SaaS Pricing Page Extractor & Monitor** (`$12/1k`): structured tiers, prices, free trial, SSO/SOC 2 gates, Stripe/Paddle stack + SHA-256 `pricingFingerprintHash` for weekly change alerts -> https://apify.com/gamil-labs/saas-pricing-intelligence-monitor
> 3. **B2B Buying Signals & Tech Stack Enricher** (`$10/1k`): live `/careers` ATS detection (Ashby/Greenhouse/Lever/Workable), ad pixels, CRM/analytics/payments + 0-100 intent score -> https://apify.com/gamil-labs/b2b-buying-signals-tech-enricher
>
> Free importable n8n & Make.com workflows (lead machine + weekly SaaS pricing diff alert): https://github.com/gamilalnaqolaa/apify-n8n-make-b2b-templates
>
> Feedback welcome!

---

## 3. Reddit (`r/n8n` / `r/automation`) — Value-First Share
- **Title:** Built 2 free n8n templates: (1) B2B website redesign lead machine + (2) zero-noise weekly SaaS competitor pricing diff monitor
- **Body:**
> Sharing two lightweight n8n workflows I built for agency prospecting and competitive intelligence (no heavy headless browsers or $100/mo SaaS tools needed):
>
> **1. B2B Agency Lead Machine**
> Takes a list of domains (or Google Maps scraper output) -> audits each site for missing HTTPS, missing mobile viewport, missing contact/booking forms, stale CMS, and valid business emails -> filters for Opportunity Score >= 35 -> checks `/careers` ATS (Greenhouse/Lever/Ashby) + active ad pixels/CRM -> generates personalized Gmail drafts (never auto-sends without review).
>
> **2. Weekly SaaS Competitor Pricing Alert**
> Runs every Monday, extracts pricing tiers, min/max prices, trial days, SSO/SOC 2 gates, and computes a deterministic SHA-256 `pricingFingerprintHash`. Stores the previous hash in n8n static data and only emails you when a competitor actually changes prices or packaging.
>
> Both JSON workflows (+ a Make.com blueprint) are free on GitHub:
> https://github.com/gamilalnaqolaa/apify-n8n-make-b2b-templates
>
> *(Full transparency: they call three lightweight pay-per-event Apify Actors I built, costing ~$0.01/domain with no subscription — you can also swap the HTTP nodes to anything else you prefer.)*

# Free n8n & Make.com B2B Lead & Competitor Intelligence Templates (Apify)

Production-ready, copy-paste **n8n** and **Make.com** workflow blueprints for **web agencies, B2B outbound teams, RevOps, and SaaS founders** — powered by the lightweight, Pay-Per-Event **`gamil-labs`** Apify Actor Suite (no monthly SaaS subscriptions, no headless browser bloat).

---

## Included Templates

### 1. B2B Agency Lead Machine (`n8n/b2b-agency-lead-machine.json`)
- **What it does:** Takes any list of business domains (or pipes straight from Apify's Google Maps Scraper), audits every site with [**Website Lead Enricher & Redesign Opportunity Auditor**](https://apify.com/gamil-labs/website-lead-enricher-auditor), filters for hot prospects (`redesignOpportunityScore >= 35` + verified business email), layers on live hiring/ad-pixel/CRM triggers via [**B2B Buying Signals & Tech Stack Enricher**](https://apify.com/gamil-labs/b2b-buying-signals-tech-enricher), and creates personalized Gmail drafts automatically.
- **Cost:** ~$0.018 per hot enriched lead (Pay-Per-Event on Apify, no subscriptions).

### 2. Weekly SaaS Competitor Pricing Change Monitor (`n8n/saas-competitor-pricing-alert.json`)
- **What it does:** Runs every Monday at 9:00 AM, extracts structured tiers, prices, free trials, enterprise gates (SSO/SOC 2/HIPAA), and billing stacks via [**SaaS Pricing Page Extractor & Competitor Monitor**](https://apify.com/gamil-labs/saas-pricing-intelligence-monitor), compares each competitor's deterministic SHA-256 `pricingFingerprintHash` against the previous week, and sends an instant alert **only when a competitor changes pricing or packaging**.
- **Cost:** $0.012 per competitor per week (~$0.50/month to monitor 10 competitors).

### 3. Make.com B2B Website Audit & Signals Blueprint (`make/b2b-lead-enrichment-blueprint.json`)
- **What it does:** Ready-to-import Make.com scenario chaining `gamil-labs/website-lead-enricher-auditor` and `gamil-labs/b2b-buying-signals-tech-enricher` via Apify's synchronous REST endpoint (`run-sync-get-dataset-items`).

---

## Quick Setup (2 Minutes)
1. Get a free Apify API token at [console.apify.com](https://console.apify.com).
2. In **n8n**: click **Import from File** → select `n8n/b2b-agency-lead-machine.json` or `n8n/saas-competitor-pricing-alert.json`, set `APIFY_API_TOKEN` in your n8n environment (or paste it into the HTTP Request query param), and connect your Gmail node.
3. In **Make.com**: create a new scenario → **More (...) → Import Blueprint** → upload `make/b2b-lead-enrichment-blueprint.json` and replace `YOUR_APIFY_TOKEN`.

---

## Powered by the `gamil-labs` Apify Suite
- [**Website Lead Enricher & Redesign Opportunity Auditor**](https://apify.com/gamil-labs/website-lead-enricher-auditor) — Contacts, CMS/stack, HTTPS/mobile/form audit & 0–100 Opportunity Score (`$0.008`/site)
- [**SaaS Pricing Page Extractor & Competitor Monitor**](https://apify.com/gamil-labs/saas-pricing-intelligence-monitor) — Structured tiers, prices, trials, SSO/SOC 2 gates & SHA-256 change hash (`$0.012`/site)
- [**B2B Buying Signals & Tech Stack Enricher**](https://apify.com/gamil-labs/b2b-buying-signals-tech-enricher) — Hiring/ATS detection, ad pixels, CRM/analytics/payments & 0–100 intent score (`$0.010`/domain)

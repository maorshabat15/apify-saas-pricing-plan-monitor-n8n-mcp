> **Apify Store:** [SaaS Pricing Plan Monitor](https://apify.com/maor-data-labs/saas-pricing-plan-monitor) · runs in the cloud, no scraping code to maintain.
> Import `workflow.json` into n8n, add your Apify credential, set the competitor URLs and the alert channel.

# SaaS Pricing Change Alert for n8n

Get a Slack or Telegram message whenever a competitor changes its pricing. Each week the workflow:

1. Runs the [SaaS Pricing Plan Monitor](https://apify.com/maor-data-labs/saas-pricing-plan-monitor) Actor on Apify, using the pricing pages you list.
2. Compares every plan with the previous week.
3. Sends one alert listing what changed: a price change, a new plan, a removed plan, or a new annual price.

If nothing changed, it sends nothing.

```
Every Monday 08:00 -> Run SaaS Pricing Plan Monitor -> Compare with previous run -> Slack / Telegram alert
```

## Setup (about 5 minutes)

1. In n8n, go to **Workflows → Import from File** and choose `workflow.json`.
2. **Apify token:** open the *Run SaaS Pricing Plan Monitor* node and create a **Header Auth** credential:
   - Name: `Authorization`
   - Value: `Bearer <your Apify API token>`

   You can find the token in Apify Console → Settings → API & Integrations.
3. **Your competitors:** edit `pricingUrls` in the same node's JSON body. These must be public pricing pages.
4. **Alerts:**
   - Slack: pick your Slack credential and channel in *Slack alert*.
   - Telegram: pick your bot credential and set the chat ID in *Telegram alert*.
   - Delete the node you don't need.
5. **Activate** the workflow.

The first run saves a baseline and sends nothing. From the second week on, you get alerts.

> The previous run is kept in the workflow's static data. That data is only saved for an **active** workflow; a manual "Test workflow" run does not keep it.

## Example alert

```
SaaS pricing changes detected (3):
- supabase.com | price change: Pro: 25 -> 35 USD/mo
- supabase.com | new plan: Startup (99 USD)
- linear.app | plan removed: Business
```

## Notes

- The Actor reads server-rendered HTML with a single request per page. There is no browser and no AI, so runs are fast and cheap.
- A page that fails to load (blocked, client-rendered only) is skipped. Its plans are **not** reported as "removed".
- Want daily checks? Change the trigger interval in *Every Monday 08:00*.
- Field descriptions and limitations: see the [Actor page on Apify Store](https://apify.com/maor-data-labs/saas-pricing-plan-monitor).

<!-- related-actors:start -->
## Related B2B Automation Actors by Maor Data Labs

Other ready-to-run Apify Actors from the same publisher, each with a free n8n workflow template:

- **[Shopify App Store Vendor Leads](https://apify.com/maor-data-labs/shopify-app-store-vendor-leads)** — Shopify App Store apps with vendor, website, rating and contact details. n8n template: [apify-shopify-app-store-vendor-leads-n8n-mcp](https://github.com/maorshabat15/apify-shopify-app-store-vendor-leads-n8n-mcp)
- **[Shopify Catalog & Price Monitor](https://apify.com/maor-data-labs/shopify-b2b-catalog-monitor)** — products, prices, discounts, SKUs and stock from any Shopify store. n8n template: [apify-shopify-b2b-catalog-monitor-n8n-mcp](https://github.com/maorshabat15/apify-shopify-b2b-catalog-monitor-n8n-mcp)
- **[WooCommerce Store API Extractor](https://apify.com/maor-data-labs/woocommerce-store-api-extractor)** — products, prices and stock from WooCommerce stores, no login needed. n8n template: [apify-woocommerce-store-api-extractor-n8n-mcp](https://github.com/maorshabat15/apify-woocommerce-store-api-extractor-n8n-mcp)
- **[Schema.org Business Lead Extractor](https://apify.com/maor-data-labs/schema-org-business-lead-extractor)** — company name, phone, email, address and socials from business websites. n8n template: [apify-schema-org-business-lead-extractor-n8n-mcp](https://github.com/maorshabat15/apify-schema-org-business-lead-extractor-n8n-mcp)

All Actors: [apify.com/maor-data-labs](https://apify.com/maor-data-labs)
<!-- related-actors:end -->

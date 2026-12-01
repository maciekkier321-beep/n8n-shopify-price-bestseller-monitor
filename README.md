# n8n Workflow: Shopify Competitor Price, Discount & Bestseller Monitor

Ready-to-import **n8n workflow template** for e-commerce brands, dropshippers, and pricing analysts. Automatically scrapes competitor Shopify catalogs in seconds (browserless JSON API), ranks products by best-selling order, calculates active discount percentages, and flags discounted items for Slack, Email, Airtable, or Google Sheets alerts.

Powered by the **Shopify Store Product, Price & Bestseller Scraper** Actor on Apify Store:
https://apify.com/lupik/shopify-product-price-scraper

## What this workflow automates
- **Bestseller Tracking:** Extracts products ordered by Shopify's live `best-selling` feed with automatic fallback to `/products.json`.
- **Live Price & Discount Alerts:** Captures minimum variant `price`, `compareAtPrice`, and calculated `discountPercent`, routing active promotions through the final `IF` node.
- **Stock & SKU Monitoring:** Tracks `inStock` status, `variantsCount`, `skus`, `vendor`, `productType`, and `mainImage` for every product.
- **Easy Scheduling:** Swap the Manual Trigger for an n8n Schedule Trigger to run daily or weekly competitor price checks automatically.

## Quick Setup (2 Minutes)
1. Download `n8n-shopify-price-monitor-workflow.json` from this repository.
2. In n8n, go to **Workflows -> Import from File** and select the downloaded JSON.
3. Open the **Scrape Shopify Products via Apify** node and replace `YOUR_APIFY_API_TOKEN` with your Apify API token.
4. Click **Test workflow** to pull the top 50 bestsellers and active discounts from the sample stores (`allbirds.com`, `beardbrand.com`).

## Pricing
Pay-per-event on Apify: **$0.002 per scraped product** ($2.00 per 1,000 products). Unreachable stores or empty pages are never charged.

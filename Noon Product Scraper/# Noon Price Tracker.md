# Noon Price Tracker

An n8n automation that monitors Noon product prices and automatically updates a Google Sheet when a price changes.

## How It Works

1. **Schedule Trigger** — Runs the workflow every 6 hours.
2. **Google Sheets** — Retrieves the list of products and their Noon URLs.
3. **Build Apify Input** — Collects the product URLs into a format suitable for scraping.
4. **Apify** — Scrapes the Noon product pages and returns product details and current prices.
   - Instead of using an HTTP Request node, this workflow uses the **Apify n8n node** to run the Noon Product Scraper.
5. **Compare Prices** — Extracts the current price and compares it with the previous price stored in Google Sheets.
6. **Price Changed?** — Checks whether the product price has changed.
7. **Update Price** — If a change is detected, the Google Sheet is updated with the new price and timestamp.
8. **No Change** — If there is no price change, the workflow ends without modifying the product data.

## Technologies

- **n8n** — Workflow automation
- **Apify** — Web scraping
- **Google Sheets** — Product and price storage
- **JavaScript** — Data processing and price comparison

## Key Features

- Automated price monitoring
- Scheduled execution every 6 hours
- Multiple product URL support
- Price-change detection
- Automatic Google Sheets updates
- Uses **Apify instead of direct HTTP requests** for Noon scraping
- Handles sale prices and regular prices

## Workflow

**Schedule → Google Sheets → Build Apify Input → Apify Scraper → Compare Prices → Price Changed? → Update Google Sheets**
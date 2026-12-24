# ScrapeForge Multi-Retailer Review Extractor

Export customer reviews from **Amazon, Target, and Walmart** to a clean, analysis-ready CSV. Import a spreadsheet of product links or paste URLs, collect available reviews in your browser, and export the results for Excel or Google Sheets.

**Product page:** https://scrapeforge-tools.store/review-extractor/  
**Website:** https://scrapeforge-tools.store/  
**Privacy policy:** https://scrapeforge-tools.store/privacy.html

## Product Demo

**Click the video preview below to watch the full product demo on YouTube.**

[![Click to watch the ScrapeForge product demo](https://img.youtube.com/vi/zRYF9g_Byu0/hqdefault.jpg)](https://www.youtube.com/watch?v=zRYF9g_Byu0)

The demo shows a CSV containing Amazon, Target, and Walmart product links being imported, scanned, and exported.

## What it does

ScrapeForge is a Chrome side-panel extension for brand researchers, category managers, e-commerce analysts, and product researchers who need to review customer feedback across multiple retailers.

- **Import the spreadsheet you already have.** Smart Auto-Detect finds product URLs in any column, with or without headers, and supports comma- or semicolon-separated CSV files.
- **Detect the active product tab.** Open an Amazon, Target, or Walmart product page and the side panel can pick up its URL automatically. It follows tab changes without overwriting URLs you entered yourself.
- **Collect reviews across retailers.** Run review collection for supported Amazon, Target, and Walmart product pages from one side panel.
- **Star-Filter Slicing.** Collect reviews through separate 5-star-to-1-star rating filters where the retailer makes those results available.
- **Remove duplicate reviews.** Reviews are de-duplicated across the run using `retailer + review_id`, helping prevent repeats when product variants share a review pool.
- **Pause and resume around security checks.** If a retailer displays a CAPTCHA or sign-in prompt, the scan pauses while preserving its progress. Complete the check in the retailer's tab; the extension can detect when the page is clear and resume. Manual Pause and Resume controls are also available.
- **Export an Excel-friendly CSV.** Files use UTF-8 with a BOM so accented characters and emoji display correctly in spreadsheet apps.
- **Keep review data local.** Scanning, parsing, de-duplication, and CSV creation run in your browser. Only Pro license checks connect to the licensing service.

## How it works

1. Import a CSV of product links, paste URLs, or open a supported product page and let the extension detect its URL.
2. The extension identifies supported retailers, groups the links, and removes duplicate product URLs.
3. It collects available reviews and applies rating filters where supported.
4. If a retailer requires a CAPTCHA or sign-in, the scan pauses and preserves its current progress.
5. Review records are de-duplicated and prepared for CSV export.

### Review collection flow

```mermaid
flowchart TD
    A[Import CSV, paste URLs, or detect active tab] --> B[Find and validate product links]
    B --> C[Remove duplicate links and group by retailer]
    C --> D[Collect available reviews]
    D --> E[Apply rating filters where supported]
    E --> F[Pause if a retailer requires a security check]
    F --> G[Resume after the user completes the check]
    G --> H[Parse and de-duplicate review records]
    H --> I[Export Excel-ready CSV]
```

## Observed test results

The following results were observed in live browser tests. They are **test observations, not guaranteed review counts**. Results vary with retailer availability, product, account/session state, pagination, and changes to retailer websites.

| Retailer | Observed result | Notes |
| --- | --- | --- |
| **Target.com** | **1,254+ unique reviews** in a single run | Deep pagination remained stable during the test. |
| **Walmart.com** | **Up to 800 unique reviews** | Tested across adaptive iterations; security checks required pause-and-resume. |
| **Amazon.com** | Full slicing in a logged-in session; 8 top reviews when unauthenticated | Amazon applies strict sign-in and rate limits. Results depend heavily on the active browser session. |

## CSV export fields

Each row represents one customer review. The export contains these 11 fields:

| Column | Description |
| --- | --- |
| `retailer` | `amazon`, `target`, or `walmart` |
| `brand` | Brand name shown on the product page |
| `product_name` | Product title |
| `product_id` | ASIN (Amazon), TCIN (Target), or item ID (Walmart) |
| `review_id` | The retailer's review identifier |
| `star_rating` | Rating from 1 to 5 |
| `review_title` | Review headline, when available |
| `full_review_text` | Review text, when available |
| `review_date` | Date in `YYYY-MM-DD` format, when available |
| `verified_purchase` | `Yes` or `No`, when available |
| `helpful_votes` | Helpful-vote count, when available |

## Plans

| Plan | Price | Includes |
| --- | --- | --- |
| **Free** | **$0** | 30 reviews per product, 2 links per batch, 3 runs per day; Star-Filter Slicing is not included. |
| **Monthly Pro** | **$3/month** | Unlimited reviews per product, no batch-size limit for CSV imports, unlimited daily runs, and Star-Filter Slicing. |
| **Lifetime Pro** | **$12 one-time** | Pro features with no recurring subscription. |

One Pro license key works on up to **4 devices**. To move a license, use **Deactivate / Clear** in Settings on the current device to free a slot.

- [Get Monthly Pro](https://www.creem.io/payment/prod_27m7z4nVc3uSmhuwKTu6LH)
- [Get Lifetime Pro](https://www.creem.io/payment/prod_5nxC1HI9t0KA4tpIj0FxSy)

## Privacy and data handling

- **Review data stays in your browser.** Product lists, collected reviews, parsing, de-duplication, and CSV creation are not sent to a ScrapeForge review-processing server.
- **No account required.** The extension does not ask you to create a ScrapeForge account.
- **Limited online license check.** Pro activation sends the license key and a random device ID to the licensing service. It does not send your product list or collected reviews.
- **Uses your retailer session.** Requests use the browser's existing retailer sessions. The extension does not ask for or store retailer passwords.
- **Temporary export history.** Export history is kept locally and automatically cleaned up after 24 hours.
- **Spreadsheet safety.** Review text that could be interpreted as a spreadsheet formula is neutralized before it is written to CSV.

Read the full [Privacy Policy](https://scrapeforge-tools.store/privacy.html).

## Important limitations

- Retailers can change their website layouts, review endpoints, pagination, sign-in requirements, and anti-bot systems. These changes can affect collection until the extension is updated.
- Amazon may require an active, signed-in browser session for deeper review pagination. Unauthenticated access can return only a small set of featured reviews.
- Walmart may display a security check during collection. The extension pauses; the user must complete the check in the retailer's tab before collection can continue.
- Keep the Chrome side panel open while a scan is running.
- Review availability and extraction results depend on the retailer and product. The extension cannot guarantee that every review will be accessible.
- Use the extension only for data you are permitted to collect, and follow the applicable retailer terms and laws.

## About this repository

This repository is a **public product overview and documentation page**. It explains what ScrapeForge does, how its workflow operates, and what users can expect. The production extension source code is proprietary and is not included here.

For product information, visit the [ScrapeForge Review Extractor page](https://scrapeforge-tools.store/review-extractor/). For support, contact **scrapeforge.support@gmail.com**.

© ScrapeForge Tools. All rights reserved.

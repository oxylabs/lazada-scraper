# Lazada Scraper API

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=lazada-scraper&utm_campaign=banner&groupid=877)

<p align="left">
  <a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=lazada-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%9A%80_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
  <a href="https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=lazada-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%9A_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
  <a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=lazada-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%8A_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
  <a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/%F0%9F%92%AC_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
  <a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/%E2%96%B6%EF%B8%8F_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>
</p>

Oxylabs’ [Lazada Scraper](https://oxylabs.io/products/web-api/scrape/ecommerce/lazada?utm_source=github&utm_medium=referral&utm_content=lazada-scraper&groupid=877) is a dedicated endpoint for collecting public Lazada data, so you do not have to build and maintain the fetching layer yourself. New projects reach it through [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=lazada-scraper&groupid=877); this brief guide explains how the Lazada Scraper works and provides code examples you can run.

- [What is the Lazada Scraper?](#what-is-the-lazada-scraper)
- [How it works](#how-it-works)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

## What is the Lazada Scraper?

Lazada runs a separate storefront per Southeast Asian market, each with its own prices,
currency and availability, and its pages are rendered client-side. The Lazada Scraper is Oxylabs'
Web API pointed at those pages: it handles proxy selection, rendering and retries, and returns the
page or parsed fields.

The per-market split is the thing to plan for. A price is only meaningful alongside the storefront
it came from, so geo-targeting the request matters more here than on a single-market site.

> **About this guide:** Web Scraper API is currently available to existing customers only — the documentation now lists it as *Web Scraper API (Classic)*. It is kept for customers who already use Web Scraper API. If you are new to Oxylabs, use [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=lazada-scraper&groupid=877) and the [Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=lazada-scraper&groupid=877) instead.

## How it works

You can get Lazada results by providing your own URLs to our service. We can return the HTML for any Lazada page you like.

### Python code example

The example below illustrates how you can get HTML of Lazada page.

```python
import requests
from pprint import pprint

# Structure payload.
payload = {
    'source': 'universal',
    'url': 'https://www.lazada.com.ph/'
}

# Get response.
response = requests.request(
    'POST',
    'https://realtime.oxylabs.io/v1/queries',
    auth=('user', 'pass1'),
    json=payload,
)

# Instead of response with job status and results url, this will return the
# JSON response with the result.
pprint(response.json())
```
Find code examples for other programming languages [**here**](https://github.com/oxylabs/lazada-scraper/tree/main/code%20examples)

### Output Example
```json
{
  "results": [
    {
      "content": "<!DOCTYPE html><html><head><script type=\"text/javascript\" async=\"\" src=\"//g.lazcdn.com/g/lzdmod/im/5 ... </html>",
      "created_at": "2023-12-18 10:29:11",
      "updated_at": "2023-12-18 10:29:44",
      "page": 1,
      "url": "https://www.lazada.com.ph/",
      "job_id": "7142460784642125825",
      "status_code": 200
    }
  ]
}
```
With our Lazada Scraper, you can seamlessly procure public data from any Lazada webpage. Gather important product information, such as brands, item availability, or shipping details, for understanding the market dynamics and outperforming your rivals. Should you have any queries, feel free to reach out to our support team through live chat or email us at support@oxylabs.io.

## Practical use cases

| Use case | What you collect |
| --- | --- |
| Cross-market price comparison | The same product across country storefronts |
| Competitor monitoring | Rival listings, prices and promotions |
| Category research | What is sold in a category, and at what price points |
| Review and rating analysis | Customer feedback per product |
| Seller tracking | A merchant's catalogue and pricing |
| Promotion monitoring | When campaign pricing starts and ends |

## Why choose Oxylabs?

- **Access handled for you:** JavaScript rendering, proxy rotation and traffic challenges are the service's problem, not your code's.
- **One of the largest proxy pools on the market:** 175M+ residential IPs across 195 countries, with country, city, state, ZIP, ASN and coordinate-level targeting.
- **Output you can use:** Markdown, HTML, structured JSON or a screenshot, chosen per request.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=lazada-scraper&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### Which Lazada markets can I collect?

Any public storefront — point the request at that market's domain and set the matching geo-location.

### Does it render JavaScript?

Yes. Rendering happens server-side, so you do not run a browser.

### Can I get structured output?

The example returns HTML; parsed output is available for supported targets.

### How do I handle pagination?

One request per results page — loop over the page parameter.

### Is scraping Lazada legal?

Public product data is generally collectable; the site's terms still apply. Take legal advice for anything commercially important.

## Learn more

- [Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=lazada-scraper&groupid=877)
- [All e-commerce targets](https://oxylabs.io/products/web-api/scrape/ecommerce/lazada?utm_source=github&utm_medium=referral&utm_content=lazada-scraper&groupid=877)
- [Pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=lazada-scraper&groupid=877)
- [Integrations and code examples](https://oxylabs.io/resources/integrations?utm_source=github&utm_medium=referral&utm_content=lazada-scraper&groupid=877)
- [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=lazada-scraper&groupid=877)

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=lazada-scraper&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.

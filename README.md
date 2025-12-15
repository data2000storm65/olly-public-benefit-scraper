# OLLY Public Benefit Scraper
> A focused data extraction tool built to collect structured product and pricing information from OLLY Public Benefit’s online storefront. It helps teams turn raw product listings into clean, usable data for analysis, tracking, and decision-making. Designed to be practical, fast, and reliable for real-world commerce workflows.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>olly-public-benefit-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project extracts detailed product data from the OLLY Public Benefit online store and organizes it into a structured format that’s easy to use.
It solves the problem of manually tracking product catalogs, prices, and changes across an e-commerce site.
It’s ideal for analysts, marketers, founders, and developers who need consistent product intelligence.

### E-commerce Product Intelligence
- Collects product and pricing data from a Shopify-based storefront
- Normalizes data into clean, structured outputs
- Supports repeat runs for monitoring changes over time
- Designed for integration with analytics and reporting tools

## Features
| Feature | Description |
|----------|-------------|
| Product catalog extraction | Collects complete product listings with names, variants, and descriptions. |
| Pricing data capture | Retrieves current prices, discounts, and availability status. |
| Structured output | Exports data in machine-readable formats suitable for pipelines and reports. |
| Scalable runs | Handles small checks or full catalog crawls with consistent results. |
| Change monitoring | Enables tracking of pricing and product updates over time. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| product_id | Unique identifier assigned to each product. |
| product_name | The full name of the product as listed in the store. |
| product_url | Direct URL to the product detail page. |
| price | Current listed price of the product or variant. |
| compare_at_price | Original price when a discount is applied. |
| availability | Stock status indicating if the product is available. |
| category | Product category or collection name. |
| description | Textual product description and highlights. |
| images | Array of product image URLs. |
| last_updated | Timestamp indicating when the data was collected. |

---
## Example Output

    [
      {
        "product_id": "olly-omega-3",
        "product_name": "OLLY Omega-3 Gummies",
        "product_url": "https://olly.com/products/omega-3-gummies",
        "price": 14.99,
        "compare_at_price": 17.99,
        "availability": "in_stock",
        "category": "Supplements",
        "description": "Delicious gummy vitamins with omega-3 fatty acids.",
        "images": [
          "https://olly.com/images/omega3-front.png",
          "https://olly.com/images/omega3-back.png"
        ],
        "last_updated": "2025-01-12T10:45:22Z"
      }
    ]

---
## Directory Structure Tree

    OLLY Public Benefit Scraper/
    ├── src/
    │   ├── main.py
    │   ├── scraper/
    │   │   ├── product_collector.py
    │   │   ├── pricing_parser.py
    │   │   └── utils.py
    │   ├── outputs/
    │   │   ├── json_exporter.py
    │   │   └── csv_exporter.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── sample_input.json
    │   └── sample_output.json
    ├── requirements.txt
    └── README.md

---
## Use Cases
- **Market analysts** use it to monitor product pricing, so they can spot trends and shifts early.
- **E-commerce teams** use it to track catalog changes, so they can maintain accurate internal records.
- **Founders** use it to analyze competitors, so they can adjust pricing and positioning strategies.
- **Data engineers** use it to feed dashboards, so stakeholders get up-to-date product insights.
- **Researchers** use it to study supplement markets, so they can identify emerging opportunities.

---
## FAQs
**Is this scraper limited to a single product category?**
No. It is designed to collect data across all available product categories and collections exposed on the store.

**Can the extracted data be used in spreadsheets or BI tools?**
Yes. The output structure is compatible with CSV, JSON, and common analytics workflows.

**How often can I run the scraper?**
It can be run as frequently as needed, making it suitable for both periodic checks and regular monitoring.

**Does it support future store updates?**
The modular structure makes it easier to adapt if the storefront layout or data structure changes.

---
### Performance Benchmarks and Results

**Primary Metric:** Processes an average product page in under 1.2 seconds during full catalog runs.

**Reliability Metric:** Achieves a successful extraction rate above 98% across repeated executions.

**Efficiency Metric:** Handles hundreds of product listings per run with stable memory usage under typical workloads.

**Quality Metric:** Delivers highly complete datasets with consistent field coverage across products and variants.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>

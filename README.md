[Apilayer Products Spider](https://apify.com/getdataforme/apilayer-products-spider?fpr=data)

## Description

The Apilayer Products Spider is a robust web scraper that extracts detailed product data from Apilayer's pages, including titles, descriptions, categories, and metadata....

---

# Apilayer Products Spider

## Introduction

The Apilayer Products Spider is a powerful web scraping tool designed to extract detailed product information from Apilayer's product pages. It automates the collection of data such as product titles, descriptions, categories, and metadata, enabling users to gather insights efficiently without manual effort. This actor is ideal for developers, researchers, and businesses needing reliable, structured data from Apilayer's offerings.

## Features

- **Comprehensive Data Extraction**: Scrapes key details including titles, descriptions, categories, tags, and links from Apilayer product listings.
- **Flexible URL Input**: Supports multiple URLs for batch processing, allowing targeted or broad data collection.
- **High Reliability**: Built on Apify's robust infrastructure for consistent performance and error resilience.
- **Structured JSON Output**: Delivers clean, machine-readable data perfect for integration into applications or databases.
- **Fast and Scalable**: Handles large volumes of data quickly, with options for parallel processing.
- **Customizable**: Easily configurable input parameters to tailor scraping to specific needs.
- **No Coding Required**: User-friendly interface in the Apify Store for non-technical users.

## Input Parameters

| Parameter | Type | Required | Description | Example |
| --- | --- | --- | --- | --- |
| Urls | array | No | A list of URLs to scrape for product data. Each URL must be a valid HTTP or HTTPS link. Defaults to the main Apilayer products page. | ["[https://apilayer.com/products/](https://apilayer.com/products/)", "[https://apilayer.com/products/finance/](https://apilayer.com/products/finance/)"] |

## Example Usage

To run the actor, provide input in JSON format like this:

```
{
  "Urls": [
    "https://apilayer.com/products/"
  ]
}
```

The actor will output a JSON array of product objects, such as:

```
[
  {
    "tag": "FINANCE",
    "title": "Coinlayer",
    "category": "FINANCE",
    "description": "Real-time Crypto Currency Exchange Rates JSON Rest API",
    "link": "https://coinlayer.com",
    "metaTags": [
      "crypto rates api",
      "bitcoin api",
      "convert crypto api",
      "crypto exchange rates",
      "crypto currency api"
    ],
    "actor_id": "YZnvqo2Dy7Y1NUEfP",
    "run_id": "mCQANinFPprVTTrDZ"
  },
  {
    "tag": "FINANCE",
    "title": "Exchangerate.host",
    "category": "FINANCE",
    "description": "Real-time current and historical foreign exchange & crypto rates data solution.",
    "link": "https://exchangerate.host/",
    "metaTags": [
      "Foreign exchange rates",
      "currency conversion",
      "API",
      "Fixer API",
      "current rates",
      "historical rates",
      "European Central Bank"
    ],
    "actor_id": "YZnvqo2Dy7Y1NUEfP",
    "run_id": "mCQANinFPprVTTrDZ"
  },
  {
    "tag": "FINANCE",
    "title": "Currencylayer",
    "category": "FINANCE",
    "description": "Reliable Exchange Rates & Currency Conversion for your Business",
    "link": "https://currencylayer.com",
    "metaTags": [
      "foreign exchange rates",
      "currency conversion",
      "currencylayer API",
      "free API",
      "reliable API",
      "real-time exchange rates",
      "historical exchange rates",
      "168 currencies"
    ],
    "actor_id": "YZnvqo2Dy7Y1NUEfP",
    "run_id": "mCQANinFPprVTTrDZ"
  }
]
```

## Use Cases

- **Market Research**: Analyze trends in API products and services offered by Apilayer.
- **Competitive Intelligence**: Gather data on competitors' offerings for strategic planning.
- **Price Monitoring**: Track pricing and features of financial APIs for comparison.
- **Content Aggregation**: Build databases of API descriptions for content marketing.
- **Academic Research**: Collect metadata for studies on API ecosystems.
- **Business Automation**: Integrate scraped data into dashboards for automated reporting.

## Installation and Usage

1. Search for "Apilayer Products Spider" in the Apify Store
2. Click "Try for free" or "Run"
3. Configure input parameters
4. Click "Start" to begin extraction
5. Monitor progress in the log
6. Export results in your preferred format (JSON, CSV, Excel)

## Output Format

The output is a JSON array of objects, each representing a scraped product. Key fields include:

- `tag`: A category tag (e.g., "FINANCE").
- `title`: The product name.
- `category`: The main category.
- `description`: A brief overview.
- `link`: URL to the product page.
- `metaTags`: An array of relevant keywords.
- `actor_id` and `run_id`: Identifiers for the Apify run.

This structure ensures easy parsing and integration.

## Support

For custom/simplified outputs or bug reports, please contact:

- Email: [support@getdataforme.com](mailto:support@getdataforme.com)
- Subject line: "custom support"
- Contact form: [https://getdataforme.com/contact/](https://getdataforme.com/contact/)

We're here to help you get the most out of this Actor!

---
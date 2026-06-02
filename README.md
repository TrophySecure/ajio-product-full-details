[Ajio Product Full Details](https://apify.com/scrapeai/ajio-product-full-details?fpr=data)

# 🛍️ AJIO Product Scraper - Full Details

This Apify actor scrapes product data from AJIO.com, one of India's leading fashion e-commerce platforms. Search by keyword to collect comprehensive product information including name, brand, price, discount, images, ratings, and more. Perfect for market research, price comparison, and e-commerce analytics.

## ✅ Use Cases

- 📊 Conduct market research on fashion products
- 💰 Monitor pricing and discount trends
- 🏷️ Track competitor products and brands
- 📈 Build price comparison datasets
- 🎯 Analyze product ratings and reviews

## 📥 Input Configuration

You can customize the actor using the following input fields:

```
{
    "searchText": "Women - Shirts",
    "sort": "relevance",
    "pageSize": 45,
    "maxPages": 1
}
```

### 🧾 Fields Explained

| Field | Type | Description |
| --- | --- | --- |
| `searchText` | string | Search query for products (e.g., "Women - Shirts", "Men - T-Shirts") |
| `sort` | string | Sort order for results (see options below) |
| `pageSize` | number | Number of products per page (1-45, default: 45) |
| `maxPages` | number | Maximum number of pages to scrape (1-100, default: 1) |

### 📊 Sort Options

| Code | Description |
| --- | --- |
| `relevance` | Sort by relevance (default) |
| `discount-desc` | Sort by highest discount |
| `prce-asc` | Sort by price (lowest first) |
| `prce-desc` | Sort by price (highest first) |
| `newn` | Sort by newest arrivals |
| `rating` | Sort by customer ratings |

## 📤 Output

The actor returns a dataset containing structured product records. Each record includes comprehensive details about the product.

### 🧩 Sample Output

```
{
    "name": "Women Checked Relaxed Fit Shirt",
    "fnlColorVariantData": {
        "brandName": "DNMX"
    },
    "price": {
        "displayformattedValue": "₹356",
        "value": 356
    },
    "wasPriceData": {
        "displayformattedValue": "₹699"
    },
    "discountPercent": "(49% off)",
    "images": [
        {
            "url": "https://assets.ajio.com/medias/sys_master/..."
        }
    ],
    "url": "https://www.ajio.com/dnmx-women-checked-relaxed-fit-shirt/p/443083479_offwhite"
}
```

### 📋 Output Fields

| Field | Type | Description |
| --- | --- | --- |
| `name` | string | Product name/title |
| `fnlColorVariantData.brandName` | string | Brand name |
| `price.displayformattedValue` | string | Formatted current price |
| `price.value` | number | Numeric price value |
| `wasPriceData.displayformattedValue` | string | Original price before discount |
| `discountPercent` | string | Discount percentage |
| `images` | array | Array of product image URLs |
| `url` | string | Direct product page URL |

## 🔍 Data Source

- ✓ Data fetched from AJIO.com using browser automation
- ✓ Stealth mode to avoid bot detection
- ✓ Comprehensive product information extraction
- ✓ Automatic deduplication of products

## 🔒 Proxy Configuration

This actor uses Playwright with stealth settings. For production use, configure proxy:

```
{
  "useApifyProxy": true,
  "apifyProxyGroups": ["RESIDENTIAL"],
  "apifyProxyCountry": "IN"
}
```

## 🚀 How to Use

1. Open the actor in Apify Console
2. Click "Try actor" or create a new task
3. Enter your search text (e.g., "Women - Shirts")
4. Configure sort order and page settings
5. Run the actor
6. Download results in JSON, CSV, or Excel format

## ⚙️ Advanced Input Example

```
{
    "searchText": "Men - Jeans",
    "sort": "discount-desc",
    "pageSize": 45,
    "maxPages": 5
}
```

## 🛠️ Tech Stack

- **Apify SDK** — actor orchestration and data handling
- **Playwright** — browser automation with stealth capabilities
- **Node.js 18+** — runtime environment

## 📊 Data Processing Features

- ✓ Browser-based scraping to bypass bot protection
- ✓ Stealth mode with anti-detection measures
- ✓ Automatic duplicate detection
- ✓ Structured data parsing and normalization
- ✓ Comprehensive logging and error handling

## 🔧 Local Development

### Installation

```
$npm install
```

### Running the Actor

```
$npm start
```

### Validation

Validate all generated datasets against the schema:

```
$node validate-datasets.js
```

### Code Quality

Format code:

```
$npm run format
```

Check linting:

```
$npm run lint
```

## 🤝 Support

For issues, questions, or feature requests, please refer to the Apify documentation or contact support.
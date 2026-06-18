[Facebook Marketplace Us Scraper Pro](https://apify.com/hello.datawizards/Facebook-Marketplace-US-Scraper-Pro?fpr=data)

---

# 🚀 Facebook US Marketplace Scraper Pro · Apify Actor

Extract **detailed product listings** from **Facebook US Marketplace** in clean, structured JSON – ideal for e-commerce insights, resale intelligence, or market research.
Built and maintained by [DataWizards](https://linkedin.com/in/data-wizards-aa8080342).

---

## 📌 What Is `Facebook US Marketplace Scraper Pro`?

The `Facebook US Marketplace Scraper Pro` Apify Actor allows you to **scrape real-time product listings directly from Facebook Marketplace (US)**.
With a simple search query input, you can collect structured data such as **title, price, location, availability, and direct listing URLs** — no manual browsing required.

Perfect for **resellers, analysts, e-commerce professionals, and data researchers** who need **scalable, reliable, and up-to-date Facebook Marketplace data**.

---

## 🧠 Key Features

- ✅ **Structured JSON Output** for easy integrations
- ✅ Extracts **title, price, location, status (sold/pending), and images**
- ✅ Supports **search queries** (e.g., `"bike"`, `"iPhone"`, `"furniture"`)
- ✅ Proxy support via **Apify Residential Proxy** for reliable results
- ✅ Lightweight, fast, and designed for scale

---

## 🛠️ Input Schema

Here’s an example input for searching `"bike"` listings:

```
{
  "proxyConfiguration": {
    "useApifyProxy": true,
    "apifyProxyGroups": ["RESIDENTIAL"]
  },
  "search_queries": "bike"
}
```

### 🔐 Proxy Configuration

- **useApifyProxy**: Set to `true` (required).
- **apifyProxyGroups**: `"RESIDENTIAL"` recommended for stable results and reduced blocking.

---

## 📤 Output Example

```
[
  {
    "Title": "Bike",
    "Image_url": "https://scontent.fmem1-2.fna.fbcdn.net/v/t45.5328-4/542967374.jpg",
    "Previous_amount": "$60",
    "Amount": "60.00",
    "Location_display_name": "Mastic, New York",
    "Location": "Mastic",
    "State_Abbreviations": "NY",
    "Pending": false,
    "Sold_item": false,
    "Url": "https://www.facebook.com/marketplace/item/1084772983837909"
  },
  {
    "Title": "Gravel BMC Kaius 2024 full carbon sram rival 12 speed size 51",
    "Image_url": "https://scontent.fyyz1-2.fna.fbcdn.net/v/t45.5328-4/543628562.jpg",
    "Previous_amount": "$0",
    "Amount": "0.00",
    "Location_display_name": "Cidra, Puerto Rico",
    "Location": "Cidra",
    "State_Abbreviations": "PR",
    "Pending": false,
    "Sold_item": false,
    "Url": "https://www.facebook.com/marketplace/item/1949820292522774"
  }
]
```

---

## 🚀 Use Cases

- 🛍️ **Resale Market Research** – Track price trends for secondhand goods
- 📈 **Competitor Monitoring** – Analyze local marketplace activity
- 🤖 **E-commerce Automation** – Feed data into price comparison tools
- 📊 **Business Intelligence** – Aggregate listings for analytics dashboards
- 🔎 **Local Market Insights** – Understand demand across US states

---

## ✅ Best Practices

- Always use **RESIDENTIAL proxies** for large-scale scraping.
- Focus queries (e.g., `"mountain bike"` instead of `"bike"`) for more targeted results.
- Avoid unnecessary repeated calls to prevent throttling.
- Store scraped data in **datasets** or **external DBs** for future analysis.

---

## 🧰 Need Customization?

Want extra fields, custom filters, or simplified outputs?

**DataWizards are ready for you!**

📩 Email: [hello.datawizard@gmail.com](mailto:hello.datawizard@gmail.com)
✉️ **Subject**: `Facebook US Marketplace Scraper Pro – Custom Support`
🔗 Connect: [linkedin.com/in/data-wizards-aa8080342](https://linkedin.com/in/data-wizards-aa8080342)

---

## 🤝 Support & Bug Reports

Spotted a bug or need help?

📧 Email: `hello.datawizard@gmail.com`
✉️ **Subject**: `Bug Report – Facebook US Marketplace Scraper Pro`
Or report an issue directly on [Apify](https://apify.com/).

 

### 🏁 Start scraping smarter with `Facebook US Marketplace Scraper Pro` — the easiest way to extract real-time Facebook Marketplace data like a pro.

---
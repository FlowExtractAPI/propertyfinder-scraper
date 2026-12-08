**[PropertyFinder Scraper](https://apify.com/dz_omar/propertyfinder-scraper?fpr=smcx63)** extracts **real estate listings from PropertyFinder** across the **UAE, Saudi Arabia, Bahrain, Egypt and Qatar**. Paste any PropertyFinder search URL and get **prices, locations, agent and broker contacts, amenities, images and full property specifications** as structured data.

Perfect for **real estate agencies**, **property investors** and **market analysts** who need Gulf and Egyptian property data without copying listings by hand.

## What does PropertyFinder Scraper do?

- **Any search URL, five countries** — propertyfinder.ae, .sa, .bh, .eg and .qa; mix countries, languages and filters in one run.
- **English and Arabic pages** — both language versions of every site are supported.
- **Agent and broker contacts** — names, emails, phone numbers and WhatsApp contact options.
- **Optional full-detail enrichment** — reference codes, price per area, location hierarchy, floor plans, 360° views, regulatory (RERA) data and more.
- **Crash-safe** — progress is saved and the run resumes where it stopped.

### Which countries are supported?

| Country | Domain | Languages |
|---------|--------|-----------|
| UAE | propertyfinder.ae | English, Arabic |
| Saudi Arabia | propertyfinder.sa | English, Arabic |
| Bahrain | propertyfinder.bh | English, Arabic |
| Egypt | propertyfinder.eg | English, Arabic |
| Qatar | propertyfinder.qa | English, Arabic |

### What data can you extract from PropertyFinder?

| Category | Fields |
|---|---|
| Listing | `id`, `type`, `title`, `description`, `listed_date`, `details_url` |
| Price | `price.value`, `price.currency`, `price.period` (detail mode adds `price_per_area`, `payment_method`) |
| Location | `location.name`, `location.full_name`, `location.coordinates` (detail mode adds `location_tree`) |
| Property | `bedrooms`, `bathrooms`, `size`, `furnished`, `amenities` |
| Contacts | `agent` (name, email, super-agent flag), `broker` (name, email, phone), `contact_options` (email, phone, WhatsApp) |
| Media | `images` (detail mode adds `community_images`, `tower_images`, `floor_plans`, `video_id`, `view_360`) |

### Why use PropertyFinder Scraper on Apify?

Running it on Apify gives you **API access**, **scheduling**, **monitoring**, **integrations** (Make, Zapier, n8n, webhooks) and **proxy rotation** without managing infrastructure. 100 listings without detail pages take about 15–20 seconds.

## How to scrape PropertyFinder

1. Open [PropertyFinder Scraper](https://apify.com/dz_omar/propertyfinder-scraper?fpr=smcx63) in Apify Console.
2. Run your search on any PropertyFinder site and copy the URL from the address bar.
3. Paste it into **Start URLs** (add more URLs for other countries or searches).
4. Set **Max results** (start small: `50`) and choose whether to **fetch property details**.
5. Click **Start**, then download the results as JSON, CSV or Excel, or fetch them over the API.

## How much does it cost to scrape PropertyFinder?

You pay per property saved to the dataset:

| Event | FREE | BRONZE | SILVER | GOLD |
|---|---|---|---|---|
| Property extracted | $0.006 | $0.004 | $0.0035 | $0.002 |

- **1,000 properties** cost about **$6** on the FREE plan price and **$2** on GOLD.
- Test with `maxResults: 10` first.

## Input and output examples

### Input

```json
{
  "startUrls": [
    { "url": "https://www.propertyfinder.ae/en/search?c=2&fu=0&rp=y&ob=mr" }
  ],
  "maxResults": 50,
  "fetchPropertyDetails": false
}
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `startUrls` | array | — | Any PropertyFinder search URL(s) from any supported country. Mix countries and languages freely. |
| `maxResults` | integer | 50 | Max properties per URL. Set to `0` for unlimited. |
| `fetchPropertyDetails` | boolean | `true` | Fetch the full detail page for each property. Richer data but slower. |
| `proxyConfiguration` | object | — | Not used. The Actor always connects through its own dedicated proxies; a value here is ignored. |

### Multi-country input

```json
{
  "startUrls": [
    { "url": "https://www.propertyfinder.ae/en/search?c=2&fu=0&rp=y&ob=mr" },
    { "url": "https://www.propertyfinder.sa/en/search?c=4&fu=0&rp=y&ob=mr" },
    { "url": "https://www.propertyfinder.bh/en/search?c=1&fu=0&ob=mr" },
    { "url": "https://www.propertyfinder.eg/ar/search?c=3&fu=0&ob=mr" },
    { "url": "https://www.propertyfinder.qa/en/search?c=2&fu=0&rp=m&ob=mr" }
  ],
  "maxResults": 100,
  "fetchPropertyDetails": true
}
```

### Search URL parameters

| Parameter | Values | Description |
|-----------|--------|-------------|
| `c` | 1=buy, 2=rent, 3=commercial, 4=both | Property purpose |
| `fu` | 0=any, 1=yes, 2=no | Furnished filter |
| `rp` | y=yearly, m=monthly, w=weekly, d=daily | Rental period |
| `ob` | mr=most recent, pa=price asc, pd=price desc | Sort order |
| `l` | numeric ID | Location filter |

### Output (listing mode)

With `fetchPropertyDetails: false` each record holds the data from the search results page:

```json
{
  "id": "974450",
  "type": "Apartment",
  "title": "Pet Friendly | Bright | Sea View | Navy Approved |",
  "price": {
    "value": 57000,
    "currency": "BHD",
    "period": "sell",
    "is_hidden": false
  },
  "location": {
    "id": "26",
    "name": "Al Juffair",
    "full_name": "Al Juffair, Capital Governorate",
    "coordinates": { "lat": 26.211, "lon": 50.601 }
  },
  "images": [
    {
      "small": "https://static.shared.propertyfinder.bh/.../416x272.jpg",
      "medium": "https://static.shared.propertyfinder.bh/.../668x452.jpg"
    }
  ],
  "agent": {
    "id": "5384",
    "name": "Aileen Camarillo",
    "email": "aileen@newton-properties.com",
    "is_super_agent": true
  },
  "broker": {
    "id": "745",
    "name": "Newton Properties",
    "email": "ehab@newton-properties.com",
    "phone": "+97332009944"
  },
  "bedrooms": "1",
  "bathrooms": "2",
  "size": { "value": 67, "unit": "sqm" },
  "furnished": "YES",
  "amenities": ["Barbecue Area", "Central A/C", "Shared Pool", "..."],
  "details_url": "/en/plp/buy/apartment-for-sale-...-974450.html",
  "listed_date": "2025-11-23T16:14:31Z",
  "contact_options": [
    { "type": "email", "value": "aileen@newton-properties.com" },
    { "type": "phone", "value": "+97332007020" },
    { "type": "whatsapp", "value": "+97316191073" }
  ],
  "description": "Fully Furnished Apartment..."
}
```

### Output (detail mode)

With `fetchPropertyDetails: true` each record adds:

- `listing_id`, `reference` (agent reference code), `price_per_area`, `location_tree`
- `images` with index and classification labels, `community_images`, `tower_images`
- `amenities` with code and name (e.g. `{"code": "SP", "name": "Shared Pool"}`)
- `property_details`, `regulatory_details`, `rera`
- Status flags: `is_verified`, `is_featured`, `is_premium`, `is_exclusive`, `is_direct_from_developer`, `is_new_construction`
- `completion_status`, `listing_level`, `offering_type`, `last_refreshed_at`, `share_url`, `payment_method`
- Media: `video_id`, `view_360`, `floor_plans`
- **Agent:** `total_properties`, `languages`, `position`, `rating_breakdown`, `avg_whatsapp_response_time`
- **Broker:** `logo`, `address`, `slug`, `total_properties`, `license_number`, `total_agents`

### Dataset views

| View | Purpose |
|------|---------|
| **Overview** | ID, type, title, price, location, beds, baths, size |
| **Detailed** | Full property data with description, amenities, status flags, dates |
| **Contacts** | Agent and broker details with all contact options |
| **Pricing** | Price, price per sqm and payment methods |
| **Locations** | Coordinates and location hierarchy |

## Other Actors you might need

<!-- RECOMMENDED:START (generated by apify-actor-forge/tools/recommend.py; edits inside are overwritten) -->

| Actor | What it adds |
|---|---|
| **[Idealista Scraper API](https://apify.com/dz_omar/idealista-scraper-api?fpr=smcx63)** | Any Search URL, No Result Cap & France |
| **[realestate.com.au Scraper](https://apify.com/dz_omar/realestate-com-au-scraper?fpr=smcx63)** | Buy, rent & sold listings from any search URL with agent contacts, inspections & photos |
| **[Domain.com.au Scraper](https://apify.com/dz_omar/domain-scraper?fpr=smcx63)** | Australian listings with agent contacts, nearby schools, market insights & floor plans |
| **[realestate.com.au Agents Scraper](https://apify.com/dz_omar/realestate-com-au-agents-scraper?fpr=smcx63)** | Agents & agencies by suburb or postcode: emails, phones, listing counts & median sold price |
| **[Realtor.com Scraper](https://apify.com/dz_omar/realtor-scraper?fpr=smcx63)** | Sold, Rentals & Risk Data |

<!-- RECOMMENDED:END -->

## Frequently asked questions

### Is it legal to scrape PropertyFinder?

The Actor collects publicly visible listing data. You are responsible for complying with PropertyFinder's terms and with data-protection laws (such as GDPR) when you store or use contact details. This is not legal advice.

### Do I need a PropertyFinder account?

No. Paste a public search URL — no login and no cookies.

### How fast is it?

- Listing mode: about 2–3 seconds per page of 25 properties; 100 properties in about 15–20 seconds.
- Detail mode: 5 detail pages fetched in parallel; 100 properties in about 1–2 minutes.

### What happens if a run is interrupted?

Progress is saved about every 60 seconds. After a restart or migration the run resumes where it stopped: finished URLs and already-scraped pages are skipped.

### How are errors handled?

Failed requests are retried 3 times with exponential back-off. After 3 consecutive errors on one page the run moves to the next page, and a URL that fails entirely does not stop the other URLs.

### Do I need to choose a proxy?

No. The Actor always connects through its own dedicated proxies and switches to the next one when PropertyFinder blocks a connection. A proxy setting in the input is ignored. If every proxy is refused, the run ends with a clear message and nothing is charged. The Actor uses up to 1024 MB of memory.

### Is the data always current?

Data is extracted as-is from PropertyFinder. Verify prices and availability with the agent before acting on them.

### Can I use PropertyFinder Scraper in Make, Zapier, n8n or my own code?

Yes — connect it through Apify's integrations, or call it with the Apify API and client libraries.

## Support

- 🌐 **Website:** [flowextractapi.com](https://flowextractapi.com)
- 📧 **Email:** [support@flowextractapi.com](mailto:support@flowextractapi.com)
- 💬 **GitHub:** [FlowExtractAPI](https://github.com/FlowExtractAPI)
- 💼 **LinkedIn:** [flowextract-api](https://www.linkedin.com/in/flowextract-api/)
- 🐦 **X (Twitter):** [@FlowExtractAPI](https://x.com/FlowExtractAPI)
- 📱 **Facebook:** [flowextractapi](https://www.facebook.com/flowextractapi)
- 🎵 **TikTok:** [@flowextractapi](https://www.tiktok.com/@flowextractapi)

## Legal & compliance

- **Public data only** — listing data visible to any visitor, no login, no cookies.
- **Rate limiting** — modest request rates with back-off.
- **Data protection** — no storage of personal information beyond your own dataset.
- **Commercial use** — suitable for business intelligence and research.
- No affiliation with or endorsement by PropertyFinder is implied.

---

*PropertyFinder Scraper — by FlowExtract API. Turn any website into structured data.*

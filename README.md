# CartWise

**Smarter grocery shopping starts here.**

CartWise is an independent South African grocery price-comparison platform designed to help shoppers compare available grocery products and prices across participating retailers.

The platform aims to make grocery shopping comparisons easier, clearer and more accessible, helping South African households make more informed purchasing decisions.

## 🌐 Live Website

[Visit CartWise](https://cartwise-4mb.pages.dev/)

## 🛒 Participating Retailers

CartWise supports grocery price comparisons across four major South African retailers:

- Shoprite
- Checkers
- Pick n Pay
- SPAR

Each retailer is represented using its recognisable brand colours.

### Retailer and Price Availability

**Not every retailer will have a price available for every product search.**

Product availability and pricing depend on the information returned by the connected grocery data service.

This means:

- A product may appear for one retailer but not for the others.
- Some searches may return prices from only one, two or three retailers.
- Some retailers may have no matching product or price available.
- A product may appear in search results without a price from every participating retailer.
- Certain products and retailer offers may not be included in the available data.
- Prices and promotions may change and may not always reflect the latest in-store offering.

CartWise only compares prices that are actually available in the returned data.

**An unavailable price does not mean a retailer does not sell the product.** It means no usable price was available through the connected data service at the time of the search.

CartWise does not invent, estimate or manufacture missing prices to make comparisons appear complete.

## 📊 Grocery Price Data

CartWise retrieves grocery product information and retailer offers through an integrated third-party grocery data service.

The integration allows CartWise to retrieve available product listings, retailer information, pricing and promotional details.

### Price Transparency

Please keep the following in mind:

- Product and pricing information is supplied through an external data service.
- Prices may differ from actual shelf prices at individual stores or branches.
- Retailer product coverage depends on available source data.
- Promotions and loyalty-card prices may have specific conditions.
- Prices are not guaranteed to be available for every retailer or product.
- Price information should not be interpreted as guaranteed live in-store pricing.

Where no price is available, CartWise indicates that the price is unavailable rather than displaying an invented value.

## ⚙️ Technology Stack

CartWise is built using lightweight web technologies and Cloudflare infrastructure.

- HTML5
- CSS3
- JavaScript
- Cloudflare Pages
- Cloudflare Pages Functions
- External grocery data API integration

## 🔐 Security and API Configuration

CartWise uses secure server-side environment variables to manage external API credentials.

API credentials are stored as encrypted Cloudflare environment secrets and are never intentionally exposed in public browser-side code.

API requests are processed through Cloudflare Pages Functions, keeping sensitive credentials out of the public-facing application.

Credentials must never be included in:

- Public JavaScript files
- HTML source code
- GitHub commits
- Public documentation

## 🔌 API Endpoints

| Endpoint | Description |
|---|---|
| `/api/search?q=milk` | Search available grocery products and retailer offers |
| `/api/health` | Check server-side API configuration |

## 🎯 Project Objectives

CartWise aims to:

- Make grocery price comparisons easier.
- Help shoppers identify available retailer prices and offers.
- Compare products where pricing information is available.
- Clearly communicate when retailer prices are unavailable.
- Avoid displaying fabricated or estimated prices.
- Provide a straightforward shopping comparison experience for South African consumers.

## 👩‍💻 Project Owner

**Cindy Swigelaar**

WhatsApp: [+27 66 230 9214](https://wa.me/27662309214)

## 🚧 Development Status

CartWise is under active development.

The project is being developed around API-powered grocery data, retailer comparisons and a user-friendly shopping experience.

API connectivity, product coverage, retailer availability, data freshness and comparison accuracy are subject to ongoing testing and verification.

The availability of products and prices depends on the connected third-party data service. Complete retailer coverage and pricing for every product are not guaranteed.

Features will only be described as operational once they have been tested and verified.

---

**© 2026 Cindy Swigelaar. All rights reserved.**

CartWise

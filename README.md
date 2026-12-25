
# CartWise

**Smarter grocery shopping starts here.**

CartWise is a South African grocery price-comparison platform designed to help shoppers compare available grocery products and prices across participating retailers.

The aim is to make grocery shopping comparisons easier, clearer and more accessible, helping South African households make more informed purchasing decisions.

## 🛒 Participating Retailers

CartWise is designed to compare grocery products across four major South African retailers:

- Shoprite
- Checkers
- Pick n Pay
- SPAR

Each retailer is represented using its recognisable brand colours.

### Retailer and Price Availability

**Not every retailer will be available for every product search.**

Product availability and pricing depend on the information supplied by the third-party data provider.

This means:

- A product may appear for one retailer but not for the others.
- Some searches may return prices from only one, two or three retailers.
- Some retailers may have no matching product or price available.
- A product may appear in search results without a price from every participating retailer.
- Certain products or retailer offers may not be included in the provider's available data.
- Prices and promotions may change, and information may not always reflect the latest in-store offering.

CartWise can only compare prices that are actually available in the returned data.

**An unavailable price does not mean that a retailer does not sell the product.** It means that no usable price was available through the data source at the time of the search.

CartWise does not invent, estimate or manufacture missing prices to make comparisons appear complete.

## 🌐 Live Website

[Visit CartWise](https://cartwise-4mb.pages.dev/)

## 📊 Grocery Price Data

CartWise is designed to retrieve grocery product information and retailer offers through the Loyalty Hub API.

**Data provider:** https://loyaltyhub.co.za/

**Developer documentation:** https://loyaltyhub.co.za/developers

Loyalty Hub supplies the product and pricing information used for comparisons.

### Price Transparency

Please keep the following in mind:

- Prices are supplied by a third-party data provider.
- Prices may differ from actual shelf prices at individual stores or branches.
- Retailer product coverage is dependent on available source data.
- Promotions and loyalty-card prices may have specific conditions.
- Prices are not guaranteed to be available for every retailer or product.
- Price information should not be interpreted as guaranteed live in-store pricing.

Where no price is available, CartWise should clearly indicate that the price is unavailable rather than display an invented value.

## ⚙️ Technology Stack

CartWise is built using lightweight web technologies and Cloudflare infrastructure.

- HTML5
- CSS3
- JavaScript
- Cloudflare Pages
- Cloudflare Pages Functions
- Loyalty Hub API

## 🔐 API Configuration

The Cloudflare Pages project uses an environment secret:

`LOYALTYHUB_API_KEY`

The API key must remain private and must never be included in:

- Public JavaScript files
- HTML source code
- GitHub commits
- Public documentation

API requests are handled through Cloudflare Pages Functions to avoid exposing credentials in the browser.

## 🔌 API Endpoints

| Endpoint | Description |
|---|---|
| `/api/search?q=milk` | Search available grocery products and retailer offers |
| `/api/health` | Check API-key configuration |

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

The availability of products and prices depends on the third-party data source. Complete retailer coverage and pricing for every product are not guaranteed.

Features will only be described as operational once they have been tested and verified.

---

**© 2026 Cindy Swigelaar. All rights reserved.**

CartWise

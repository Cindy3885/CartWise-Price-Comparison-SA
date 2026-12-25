
# CartWise 

**Smarter grocery shopping starts here.**

CartWise is a South African grocery price-comparison project designed to help shoppers compare product prices across participating retailers and make more informed shopping decisions.

## Retailers

CartWise supports these four retailers:

- Shoprite
- Checkers
- Pick n Pay
- SPAR

Retailer branding uses each retailer's recognisable colours.

## Website

https://cartwise-4mb.pages.dev/

## Price data

CartWise is designed to retrieve grocery product and offer information through the Loyalty Hub API.

Data provider: https://loyaltyhub.co.za/

Developer documentation: https://loyaltyhub.co.za/developers

Prices are supplied by a third-party data provider. They may differ from prices at individual stores or branches.

Prices must not be presented as verified live shelf prices.

## Technology

- HTML
- CSS
- JavaScript
- Cloudflare Pages
- Cloudflare Pages Functions
- Loyalty Hub API

## Configuration

The Cloudflare Pages project requires this environment secret:

`LOYALTYHUB_API_KEY`

Never publish the API key in frontend JavaScript, HTML, GitHub documentation or public repositories.

## API endpoints

| Endpoint | Purpose |
|---|---|
| `/api/search?q=milk` | Search grocery products |
| `/api/health` | Check API-key configuration |

## Price-data attribution

Price information should be attributed to Loyalty Hub wherever prices are displayed.

## Project owner

**Cindy Swigelaar**

WhatsApp: [+27 66 230 9214](https://wa.me/27662309214)

## Project status

CartWise is under development. API connectivity, product coverage, price freshness and comparison accuracy must be tested before being represented as fully operational.

---

© 2026 Cindy Swigelaar. CartWise.



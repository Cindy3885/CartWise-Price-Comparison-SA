# CartWise

**Shop Smart. Compare Better.**

CartWise is a South African grocery price-comparison application created to help shoppers make more informed shopping decisions.

Search for groceries, compare available prices across four major retailers, build a shopping basket and see how the cost of the same basket differs between stores.

The goal is simple:

**One shopping list. Four retailers. Better-informed shopping decisions.**

---

## Live Website

https://cartwise-4mb.pages.dev/

## Project Owner

**Created and owned by Cindy Swigelaar.**

CartWise is an independently developed project.

---

## Retailers

CartWise currently supports four South African grocery retailers:

| Retailer | Comparison |
|---|---|
| Shoprite | Product prices and available offers |
| Checkers | Product prices and available offers |
| Pick n Pay | Product prices and available offers |
| SPAR | Product prices and available offers |

Each retailer retains its own recognisable branding and colour identity throughout the application.

Retailer price coverage varies by product. Not every product will have a price available from every retailer.

---

## What CartWise Does

### 1. Individual Product Search

Search for grocery products by entering a product name, brand or description.

Search results display available product information and retailer offers, allowing shoppers to compare prices before adding an item to their basket.

The aim is to return relevant products that match the shopper's search rather than filling results with unrelated products.

### 2. Bulk Product Search

Enter or paste multiple grocery products into the bulk-search field.

- One product per line.
- Up to 25 product searches per bulk request.
- Individual product searches are processed and grouped.
- Results can be reviewed before adding products to the basket.

No spreadsheet or CSV upload is required.

### 3. Original Shopping Basket

Build a shopping basket using the products you actually intend to purchase.

CartWise supports:

- Adding products to the basket.
- Selecting product quantities.
- Increasing or decreasing quantities.
- Removing individual products.
- Clearing the basket.
- Sharing the shopping basket.

The original basket remains the shopper's selected shopping list.

### 4. Four-Retailer Basket Comparison

CartWise compares the same original basket across:

- Shoprite
- Checkers
- Pick n Pay
- SPAR

The comparison takes product quantities into account.

Where every basket item has a valid price at a retailer, CartWise can calculate a complete basket total.

Where prices are missing, the application must distinguish between:

- Products with available prices.
- Products without available prices.
- Partial basket subtotals.
- Complete basket totals.

A partial subtotal must never be presented as the complete cost of a basket.

A cheapest-retailer recommendation is only meaningful when the relevant basket prices are complete.

### 5. Automatic Alternative Shopping Basket

CartWise is being developed to go beyond simply comparing identical products.

The intended alternative-basket feature will automatically search for suitable product replacements at each retailer.

For example:

A shopper selects Albany Brown Bread for their original basket.

CartWise may identify Sasko Brown Bread as a suitable alternative at another retailer.

The system is designed to:

- Retain the original shopping basket.
- Search for alternatives with the same broad product identity.
- Allow suitable brand and product-variant differences.
- Account for different product pack sizes and quantities.
- Calculate each retailer's alternative basket independently.
- Compare the alternative basket against the original basket at that same retailer.
- Consider the total basket cost rather than requiring every replacement to be individually cheaper.
- Identify a recommended shopping destination when complete, comparable prices support the recommendation.

An alternative basket should not replace bread with flour, peanut butter with jam, or other unrelated products simply because they are cheaper.

If a suitable replacement or valid price cannot be found, the application must disclose the missing item rather than inventing a price or claiming a complete saving.

**The objective is one practical alternative basket from one retailer, not a collection of unrelated bargains across multiple stores.**

This functionality is subject to implementation and live API testing before it can be represented as fully operational.

---

## How CartWise Works

1. Search for individual grocery products or enter a complete shopping list.
2. Select the products and quantities you want.
3. Build your original shopping basket.
4. Compare available prices across the four retailers.
5. Review basket coverage and totals.
6. Use the available comparison information to make a more informed shopping decision.

The intention is to help shoppers identify a suitable single-store shopping destination rather than encouraging unnecessary trips between multiple retailers.

---

## Price Data and Accuracy

CartWise retrieves product and offer information through an external grocery data service.

The current backend configuration requests data for the Gauteng region.

Price information may include:

- Product names.
- Brands.
- Product sizes.
- Product images, where available.
- Retailer offers.
- Standard prices.
- Available loyalty prices.
- Promotional information.
- Price last-seen timestamps.
- Product links, where supplied.

### Important Price Limitations

CartWise does not independently verify physical shelf prices.

Prices and offers can change, and differences may exist between online listings and individual physical branches.

The backend currently filters out offers that:

- Do not belong to one of the four supported retailers.
- Have invalid or missing standard prices.
- Have missing or invalid last-seen timestamps.
- Are older than seven days.

The application also caches API responses, so displayed information may not reflect a retailer's latest price change immediately.

**CartWise does not guarantee that every product will have a price at every retailer.**

A missing price does not automatically mean that a product is unavailable or out of stock.

Always confirm the final price and product availability with the retailer before purchasing.

---

## Basket Comparison Rules

CartWise is designed around transparent comparisons.

The following principles apply:

1. The original basket must remain unchanged unless the shopper changes it.
2. The same original basket and quantities must be compared across the retailers.
3. Missing prices must be disclosed.
4. Partial subtotals must not be represented as complete totals.
5. Alternative products must retain the same broad product identity.
6. Different pack sizes must be accounted for when calculating quantities and costs.
7. Alternative basket savings must be calculated against the original basket at the same retailer.
8. Savings must not be invented or estimated.
9. A retailer must not be declared the cheapest when the comparison is incomplete.

These rules are central to the CartWise comparison approach.

---

## Technology Stack

CartWise is built using lightweight web technologies.

| Technology | Purpose |
|---|---|
| HTML5 | Application structure |
| CSS3 | Styling and responsive layouts |
| JavaScript | Search, basket management and comparison logic |
| Cloudflare Pages | Website hosting |
| Cloudflare Pages Functions | Backend API endpoints |
| External grocery data API | Product and retailer offer information |
| GitHub | Source-code management and version control |

The application uses a lightweight architecture without requiring a locally hosted database server.

---

## API Endpoints

CartWise uses Cloudflare Pages Functions to handle backend requests.

| Endpoint | Purpose |
|---|---|
| `/api/search?q=milk` | Search for grocery products |
| `/api/health` | Check whether the required backend configuration is present |

### Search API

The search endpoint:

- Accepts a product search query.
- Validates the search length.
- Requests product information from the external data service.
- Filters retailer offers.
- Filters outdated and invalid prices.
- Returns structured product and offer information to the frontend.

The supported retailer identifiers are:

- `shoprite`
- `checkers`
- `pnp`
- `spar`

---

## Cloudflare Configuration

CartWise requires the following encrypted environment secret in its Cloudflare Pages project:

`EXTERNAL_API_KEY`

This secret is used by the backend function to authenticate requests to the external grocery data service.

### Security

The API key must:

- Remain an encrypted Cloudflare environment secret.
- Never be placed in frontend JavaScript.
- Never be placed in public HTML.
- Never be committed to GitHub.
- Never be included in public documentation.

All external data requests requiring authentication must be handled by the backend.

---

## Repository Structure

The project uses the following structure:

```text
CartWise/
│
├── index.html
├── styles.css
├── app.js
├── cartwise.png
├── Readme.md
│
└── functions/
    └── api/
        ├── search.js
        └── health.js

## 📸 CartWise Screenshots

![CW1](https://raw.githubusercontent.com/Cindy3885/CartWise-Price-Comparison-SA/main/cw1.png)

![CW2](https://raw.githubusercontent.com/Cindy3885/CartWise-Price-Comparison-SA/main/cw2.png)

![CW3](https://raw.githubusercontent.com/Cindy3885/CartWise-Price-Comparison-SA/main/cw3.png)

![CW4](https://raw.githubusercontent.com/Cindy3885/CartWise-Price-Comparison-SA/main/cw4.png)

![CW5](https://raw.githubusercontent.com/Cindy3885/CartWise-Price-Comparison-SA/main/cw5.png)

![CW6](https://raw.githubusercontent.com/Cindy3885/CartWise-Price-Comparison-SA/main/cw6.png)

![CW7](https://raw.githubusercontent.com/Cindy3885/CartWise-Price-Comparison-SA/main/cw7.png)

COPYRIGHT CINDY SWIGELAAR

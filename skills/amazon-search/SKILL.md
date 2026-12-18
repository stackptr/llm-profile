---
name: amazon-search
description: Find products on Amazon and their current prices with the gateway's serpapi tool. Use when asked to find, compare, or price something on Amazon, instead of web search or a browser.
---

# Searching Amazon

The gateway's `serpapi__search` tool queries Amazon through SerpApi. The free plan has 250 searches a month, shared by every client and agent, and each call is one search. Use it only for Amazon, and fetch details only for finalists.

1. Find the manufacturer's part number with web search, when the item has one. Amazon listings mislabel specs and group several configurations under one listing, so search by part number rather than by specs.
2. Search for items Amazon itself sells:

   ```json
   {"params": {"engine": "amazon", "k": "<part number or query>", "emi": "ATVPDKIKX0DER", "s": "price-asc-rank"}, "mode": "compact"}
   ```

   Search results have no seller or condition fields, so `emi` (Amazon.com's merchant ID) is what keeps third-party and renewed listings out. Drop it only when asked to include other sellers.
3. Fetch details for the three to five best candidates:

   ```json
   {"params": {"engine": "amazon_product", "asin": "<ASIN>"}, "mode": "compact"}
   ```

   The current price is `product_results.extracted_price`, and the seller is `purchase_options.buy_new.features.shipper_seller.text`. There is no model-number field: match the part number or specs against the title and `about_item`, and reject a listing that doesn't match instead of reporting it as likely.
4. Report each match with its price, seller, and link (`https://www.amazon.com/dp/<ASIN>`).

If the call fails because the month's searches are used up, say so and offer to check in the browser.

# Netshoes, Zattini & Centauro Scraper - Prices, Coupons, Cart

Netshoes, Zattini and Centauro without login: keyword or photo search across the three stores, product price (Pix and card) with sizes, every published coupon tested in a real cart, and a cart saver that finds the cheapest store mix after coupons.

**[Run it on Apify](https://apify.com/pomlabs/netshoes-centauro-scraper?utm_source=github&utm_medium=readme&utm_campaign=netshoes-centauro-scraper)**: no install, free credit on a new Apify account.

Get data from **Netshoes**, **Zattini** and **Centauro** (netshoes.com.br, zattini.com.br, centauro.com.br) **without login or cookies**: search by **keyword or photo** in the three stores at once, any **product page** with the Pix and card price, list price, seller and sizes, the **coupons the stores publish**, each **tested in a real cart**, and a **cart saver** that finds the cheapest mix of stores for your items after coupons.

## Why this one

- **Three stores, one call:** the same keyword or photo returns the products of Netshoes, Zattini and Centauro side by side, with Pix and card prices.
- **Coupons that really apply:** every published coupon is put in a real cart with your items and the store's own answer decides: valid or not, the saving in R$ and the total with the coupon (Pix included).
- **Cart saver:** up to 15 links from any of the three stores; each item is matched in the other stores (same model, same gender line), each store's cart is tested with its coupons, and you get the plans side by side (all in one store, the cheapest mix) with the best one picked by the final total after coupons.
- **Shareable Centauro cart:** when the best plan has Centauro items you get a link that opens the cart already filled.
- **Photo search:** send a product photo and get the matching products in the three stores.
- Clean fields in English, prices as numbers in R$. Failed lookups are free.

## Input

| Field | What it does |
|---|---|
| `queries` | Keywords or product links, one per line. Add ` x2` after a cart item for a quantity. |
| `mode` | `auto` (default), `search`, `image`, `product`, `cart`, `coupons`. |
| `imageUrl` | Photo mode: a public image link or a `data:image/...;base64` string. |
| `stores` | Search, photo and coupons: `netshoes`, `zattini`, `centauro` (default: all). |
| `maxResults` | Products per keyword in each store. |

## Output

Product row (part):

```json
{"type": "product", "store": "netshoes", "id": "SGL-0036-026", "title": "Tênis Nike Revolution 8 Masculino", "brand": "Nike", "price": 315.78, "pixPrice": 299.99, "listPrice": 399.99, "seller": "Nike", "reviewsCount": 3215, "sizes": [{"sku": "SGL-0036-026-40", "size": {"label": "40"}, "available": true, "price": 315.78, "pixPrice": 299.99}]}
```

Cart row (part): `items[]` with `product`, `choice` and `options` (the same product in each store), `plans[]` (`all_netshoes`, `all_centauro`, `cheapest`... each with `subtotal`, `couponSaving` and `total`), `bestPlan`, `coupons` (per store: every code tested with `valid`, `discount` and `totalWithCoupon`), `currentTotal`, `couponSaving`, `totalWithCoupons`, `saving` and `centauroSharedCartUrl`.

Coupon row: `store`, `code`, `title`, `percent` or `amount`, `minimumOrder`, `endsAt`, `eligibleProductsUrl` and `source`.

## Pricing

Pay per event: each product, cart, coupon or photo row is one event. Failed lookups are not charged.

## Support, feedback and requests

Questions, bug reports, complaints, feature requests, or an idea for a new tool? Email us at **support@trawlyard.com**, in any language. We read our inbox every day and answer every message. Suggestions and feedback of every kind are welcome: tell us what you need and we will look into it.

## Call it by API

```bash
curl -X POST "https://api.apify.com/v2/acts/pomlabs~netshoes-centauro-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"queries": ["tenis nike revolution"], "stores": ["netshoes", "zattini", "centauro"]}'
```

Python:

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")
run = client.actor("pomlabs/netshoes-centauro-scraper").call(run_input={"queries": ["tenis nike revolution"], "stores": ["netshoes", "zattini", "centauro"]})
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

## Use it from Claude, Cursor or any MCP client

```bash
claude mcp add netshoes-centauro-scraper "https://mcp.apify.com?tools=pomlabs/netshoes-centauro-scraper" -t http
```

## More Actors by Trawlyard

All our Actors: [apify.com/pomlabs](https://apify.com/pomlabs?utm_source=github&utm_medium=readme&utm_campaign=netshoes-centauro-scraper)

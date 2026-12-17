# WordPress (WooCommerce) Import

Imports categories and products from a WordPress shop running WooCommerce into **one tenant**, using the WooCommerce REST API (`wc/v3`).

## 1. Credentials

In WordPress, go to **WooCommerce > Settings > Advanced > REST API > Add key**. Choose a user and set **Permissions: Read**. Copy the consumer key (`ck_...`) and consumer secret (`cs_...`).

- Use a **read-only** key; the import never writes to WooCommerce.
- The shop must be served over **https** (WooCommerce sends the key with HTTP Basic auth).
- Revoke the key in the same screen once the import is done.
- The key and secret are command-line arguments, so they end up in your shell history. Put them in variables first (as below). Never commit them or paste them into tickets.

## 2. Run

```shell
export WC_KEY=<consumer key> WC_SECRET=<consumer secret>
make dev.import.wordpress schema=<schema> host=https://shop.example.com consumer_key="$WC_KEY" consumer_secret="$WC_SECRET"
```

This runs `manage.py tenant_command import_from_woocommerce --schema=<schema> <host> <consumer_key> <consumer_secret>` in the web container. All three arguments are required; the import stops with `Missing WooCommerce import arguments: ...` if any is empty.

There are no `--dry-run` or `--limit` options. Try it on a scratch tenant first.

## How data maps

| WooCommerce | Oscar |
|---|---|
| category tree (`products/categories`) | categories, created as breadcrumbs `Parent > Child`, including empty categories |
| SKU | `Product.upc`, the match key. **Products without a SKU are skipped** (logged as `missing sku value`) |
| deepest category of the product | product class (created if missing; `requires_shipping` / `track_stock` taken from the first product) |
| name, description | title, description |
| attributes and their options | option groups + `option` attributes on the product class |
| images (`src`, `alt`) | product images with captions |
| product categories | product–category links |

## Behaviour to know

- **Created once, not updated.** Title, description, attributes and images are written only when the product is new. Re-running adds new products and category links but does not refresh existing products.
- **No price or stock.** No stock record is created, so imported products are not purchasable until you add stock records (price, stock) in the dashboard.
- **Every product is imported**, including drafts. Variations are not imported; variable products come in as a single product.
- **Runs synchronously** in the command, even though the code lives in `celery_tasks/`.
- **Not fault-tolerant:**
  - A failing image download or a database error stops the run.
  - Products saved before the failure are kept.
  - A product with no categories at all also stops the run. WooCommerce normally assigns "Uncategorized", so this is rare.
- Pagination: 100 per page until an empty page is returned.

## Errors

| Error | Meaning |
|---|---|
| `Missing WooCommerce import arguments: ...` | `host`, `consumer_key` or `consumer_secret` not passed |
| `401` / `woocommerce_rest_cannot_view` | Wrong key/secret, or the key lacks Read permission |
| `woocommerce_rest_authentication_error` / 401 over http | Use the https URL of the shop |
| `IntegrityError` on `upc` | A product's SKU already exists under a different product class (its deepest category changed) |

Compare with [[PrestaShop Import|PrestaShop-Import]], which updates existing products and imports price and stock.

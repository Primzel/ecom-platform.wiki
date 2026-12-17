# PrestaShop Import

Imports categories, products, price, stock and images from a PrestaShop shop into **one tenant**.

## 1. Credentials (pick one)

**Admin API (PrestaShop 9, recommended).** In the PrestaShop back office, go to Advanced Parameters > Admin API and create an API client with the scopes `product_read` and `category_read`. Copy the secret when it's shown; it is displayed only once.

```shell
export PRESTASHOP_CLIENT_ID=<client id> PRESTASHOP_CLIENT_SECRET=<client secret>
```

**Webservice (legacy).** Go to Advanced Parameters > Webservice, enable the webservice, and add a key with GET on `products`, `categories`, `stock_availables` and `images`.

```shell
export PRESTASHOP_WS_KEY=<key>
```

Credentials are read only from the environment. Don't put them on the command line, in files that are committed, or in tickets.

## 2. Run

```shell
make dev.import.prestashop schema=<schema> host=https://shop.example.com args="--dry-run --limit 5"
make dev.import.prestashop schema=<schema> host=https://shop.example.com
```

The Admin API is used when both client variables are set. Force one with `args="--api webservice"` or `args="--api admin"`.

| Option | Default | Meaning |
|---|---|---|
| `--api` | `auto` | `auto`, `admin` or `webservice` |
| `--locale` | first language | Admin API language, e.g. `en-US` |
| `--language` | `1` | Webservice language id |
| `--partner` | `PrestaShop` | Oscar partner for stock records |
| `--product-class` | `Default` | Product class for new products |
| `--currency` | `OSCAR_DEFAULT_CURRENCY` | Stock record currency |
| `--skip-images` | off | Don't download images |
| `--limit N` | none | At most N products |
| `--dry-run` | off | Map without writing |

## How data maps

| PrestaShop | Oscar |
|---|---|
| reference (or `PS-<id>`) | `Product.upc`, the match key, so re-runs update instead of duplicating |
| name, description (or short description), link rewrite | title, description, slug |
| active / enabled | `is_public` |
| virtual product | product class without shipping |
| category tree (without Root and Home) | categories `Parent > Child` |
| tax-excluded price | stock record `price` |
| quantity (negative becomes 0) | stock record `num_in_stock` |
| images (cover first) | product images, only when the product has none yet |

Not imported: combinations/variants, customers, orders.

## Errors

| Error | Meaning |
|---|---|
| `HTTP 401` on `/api/...` | Webservice key wrong, disabled, or the server strips the auth header |
| `Admin API token request failed ... invalid_client` | Wrong client ID / secret |
| `HTTP 403: the API client needs the ... scopes` | Add `product_read` and `category_read` |
| Warning `skipped N categories` | The shop returned an error for those categories (often the hidden Root); the import continues |
| `Refusing to import into the public schema` | Pass `--schema=<tenant>` (the make target does) |

Design and acceptance criteria: [issue #46](https://github.com/Primzel/ecom-platform/issues/46).

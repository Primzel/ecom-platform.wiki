# Sandbox test data

`seed_sandbox` fills **one store** with labelled, obviously fake `ACME-TEST` data for every product, stock, payment and shipping case, so you can test the storefront, checkout and dashboard straight away. Spec and plan: [issue #65](https://github.com/Primzel/ecom-platform/issues/65).

![Seed run: the scenario manifest](images/sandbox-test-data/15-terminal-seed-manifest.png)

## 1. Run

```shell
make dev.seed schema=<schema>                        # everything (profile=full)
make dev.seed schema=<schema> profile=minimal        # one item per case, for quick smoke runs
make dev.seed schema=<schema> only=payments,shipping # a subset; dependencies are added
make dev.seed schema=<schema> args="--dry-run"       # show what would be seeded
make dev.seed schema=<schema> args="--reset --yes"   # delete seeded rows only, then seed again
```

Underneath: `manage.py tenant_command seed_sandbox --schema=<schema> [options]`.

| Option | Default | Meaning |
|---|---|---|
| `--profile` | `full` | `minimal`: one item per case. `full`: every variation |
| `--only` | all | `site,plan,catalogue,stock,payments,shipping,customers` |
| `--domestic-country` | `GB` | Country for the domestic shipping method and the first address |
| `--dry-run` | off | Lists the seeders and scenario counts; writes nothing |
| `--reset` | off | Deletes seeded rows first (asks, or `--yes`) |
| `--allow-unlisted-db-host` | off | Allow a DB host outside `SANDBOX_SEED_DB_HOSTS`; needs `SANDBOX_SEED_ALLOWED=true` |

It is **idempotent**: everything is matched on its `ACME-TEST` key, so running it again restores the scenario state (toggles you changed, deleted rows) and never duplicates. At the end it prints a table of what was seeded and what each item tests.

### A fresh store for testing

Seed a store of its own rather than one you use for other work. Create it (for example in `manage.py shell`):

```python
import datetime
from multitenancy.models import Tenant, Domain
t = Tenant(schema_name='acme_test', name='ACME-TEST Sandbox', template_dir_name='eggs',
           paid_until=datetime.date(2099, 1, 1), on_trial=False)
t.save()  # creates and migrates the schema
Domain.objects.create(domain='acme-test.localhost', tenant=t, is_primary=True)
```

Then `make dev.tenant_setup schema=acme_test` (static files), `make dev.themes` (pins the store to the eggs theme its banners, announcement bar and footer are made for) and `make dev.seed schema=acme_test`, and browse `http://acme-test.localhost:8081/`. Add the origin to `S3_CORS_ORIGINS` (see [[Local Development|Local-Development]]) so fonts load.

## 2. What you get

### Catalogue

| Product class | Shipping | Stock tracked | Purpose |
|---|---|---|---|
| ACME-TEST Apparel | yes | yes | Variant products (color/size) |
| ACME-TEST Grocery | yes | yes | Standalone goods (weight attribute) |
| ACME-TEST Digital | no | no | Checkout without shipping |
| ACME-TEST Service | no | no | Always available |
| ACME-TEST Kitchen Sink | yes | yes | One attribute of **every** Oscar attribute type |

Plus one product option of every Oscar option type (and a required text option), two option groups (colors, sizes) and a 3-level category tree with an empty and a hidden category.

### Products

| Key | What it tests |
|---|---|
| `ACME-TEST-STD-001` | Happy path: in stock, one image, three recommended products |
| `ACME-TEST-STD-NOIMG` | Fallback image on card, quick view and gallery |
| `ACME-TEST-STD-MULTIIMG` | Five images, gallery ordering |
| `ACME-TEST-STD-PRIVATE` | Not public: hidden from storefront and search |
| `ACME-TEST-STD-NOSTOCKREC` | No stock record: unavailable |
| `ACME-TEST-STD-OPTIONS` | Every option type, required and optional, on add-to-basket |
| `ACME-TEST-STD-LONG` | Long, unicode and RTL text |
| `ACME-TEST-STD-XSS` | Script and `onerror` payloads in title and description: must render as text |
| `ACME-TEST-DIGITAL-001` | Non-shippable |
| `ACME-TEST-SERVICE-001` | Not stock-tracked |
| `ACME-TEST-KITCHENSINK` | Every attribute type filled in |
| `ACME-TEST-HOODIE` | Cheapest variant sold out: card shows the cheapest **buyable** price (From £30.00) |
| `ACME-TEST-TSHIRT` | All variants in stock at different prices |
| `ACME-TEST-SOLDOUT` | Every variant sold out: "Out of stock" |
| `ACME-TEST-SINGLEVAR` | One variant |
| `ACME-TEST-MIXEDPRIV` | One variant not public: price ignores it |
| `ACME-TEST-SEARCHVAR` | Search by a variant value ("green") finds the parent |

### Stock

| Key | State |
|---|---|
| `ACME-TEST-STOCK-LOW` | 3 in stock, threshold 5 |
| `ACME-TEST-STOCK-OUT` | 0 in stock |
| `ACME-TEST-STOCK-ALLOC` | 5 in stock, 5 allocated |
| `ACME-TEST-STOCK-OVERALLOC` | 2 in stock, 4 allocated |
| `ACME-TEST-STOCK-PARTNERS` | Two partners, two prices |
| `ACME-TEST-STOCK-NOPRICE` | Stock record without a price |
| `ACME-TEST-STOCK-FREE` / `-CENT` / `-MAX` | 0.00, 0.01 and 99,999.99 |

Prices use `OSCAR_DEFAULT_CURRENCY`.

### Payment methods

| Title | Gateway | Active | Notes |
|---|---|---|---|
| ACME-TEST COD | cod | yes | |
| ACME-TEST COD + fee | cod | yes | 2.50 non-refundable charge |
| ACME-TEST Stripe | stripe | with keys | USD, factor 100 |
| ACME-TEST Stripe JPY | stripe | no | Zero-decimal currency, factor 1; switch on to test |
| ACME-TEST PayPal | paypal | with keys | USD |
| ACME-TEST Easypaisa | easypaisa | never | Its client posts to the production URL (#72; fixed in [#76](https://github.com/Primzel/ecom-platform/pull/76): active only with sandbox keys and a non-production `EASYPAISA_ENDPOINT_URL`) |
| ACME-TEST Inactive | cod | no | Hidden at checkout |

**Sandbox keys** come from `.local.env` (git-ignored); see `.local.env.example`:

```shell
SEED_STRIPE_TEST_PUBLISHABLE_KEY=   SEED_STRIPE_TEST_SECRET_KEY=   SEED_STRIPE_TEST_SIGNING_SECRET=
SEED_PAYPAL_SANDBOX_CLIENT_ID=      SEED_PAYPAL_SANDBOX_SECRET=
SEED_EASYPAISA_SANDBOX_STORE_ID=    SEED_EASYPAISA_SANDBOX_SECRET=  SEED_EASYPAISA_SANDBOX_HASH_KEY=
```

Without them, those methods are created **inactive** with `_FAKE_` placeholders and only COD shows at checkout. Keys entered later in the dashboard are kept on the next run. Live-looking keys (`sk_live_`, `pk_live_`, `rk_live_`) are refused before anything is written. Keys are stored encrypted (`PAYMENT_SECRET_KEYS`) and never printed. The store is put on the non-public `legacy` tier (every gateway on, no limits) through the subscriptions service, so the change shows in its subscription history.

### Shipping methods

| Code | Per order | Per item | Free over | Countries |
|---|---|---|---|---|
| `acme-test-free` | 0 | 0 | | all |
| `acme-test-flat` | 5.00 | 0 | | all |
| `acme-test-per-item` | 0 | 1.50 | | all |
| `acme-test-mixed` | 3.00 | 1.00 | | all |
| `acme-test-free-over` | 7.00 | 0 | 50.00 | all |
| `acme-test-domestic` | 2.00 | 0 | | domestic only |
| `acme-test-intl` | 15.00 | 0 | | US, DE, CA, AE |

Countries are populated if the store has none.

### Users

| Email | Purpose |
|---|---|
| `customer@example.test` | Domestic and US addresses |
| `customer-noaddr@example.test` | No saved address |
| `staff@example.test` | Store staff with the payment dashboard permissions (not superuser) |

Passwords: `SEED_USER_PASSWORD` if set (applied on every run), otherwise generated for new users and printed once.

## 3. Safety

The command refuses to run (and exits non-zero) when:

| Check | Setting |
|---|---|
| Not a dev or sandbox environment | `DEBUG` off and `SANDBOX_SEED_ALLOWED` not `true`. **Never set it in production** |
| Public schema | always refused |
| Schema not allowed | `SANDBOX_SEED_SCHEMAS` (comma-separated; empty = any store schema) |
| Database host not allowed | `SANDBOX_SEED_DB_HOSTS` (default `localhost,127.0.0.1,::1,psql.primzel.com`) |
| Live-looking gateway key | always refused |

![Dry run, guards and reset](images/sandbox-test-data/gif-term.gif)

**Reset** deletes only seeded rows: products, classes, options, categories and partners with the `ACME-TEST` prefix, `acme-test-*` shipping methods, the seeded payment methods and `@example.test` users. Your own data stays; orders placed by seeded users stay but lose their user link. Shared gateway rows, Site rows and subscription history are never deleted. Image files are deleted only once the reset commits.

## 4. What it looks like

| | |
|---|---|
| ![Variant pricing](images/sandbox-test-data/01-catalogue-variants.png) Variant pricing: "From" the cheapest buyable variant, sold-out parent | ![Unicode and XSS titles](images/sandbox-test-data/03-catalogue-xss-unicode.png) XSS title rendered as text; long unicode/RTL title |
| ![Search by variant value](images/sandbox-test-data/04-search-variant-value.png) Search "green" finds parents by a variant value | ![Dashboard payment methods](images/sandbox-test-data/14-dashboard-payment-methods.png) Seeded payment methods, as the seeded staff user |

Checkout as `customer@example.test`:

![Checkout flow](images/sandbox-test-data/gif-checkout.gif)

## 5. Bugs the seed data exposes

Found on the first run against the eggs theme; see issue #65 for details. Each has its own issue; the fixes are in [#76](https://github.com/Primzel/ecom-platform/pull/76) (before/after screenshots there).

| | Bug | Seen with | Issue |
|---|---|---|---|
| F3 | The eggs add-to-cart form doesn't render product options; a product with a required option can't be bought ("This field is required." with no field) | `ACME-TEST-STD-OPTIONS` | #67 |
| F4 | Shipping country restrictions are ignored: `apps/shipping/repository.py` returns every method, so "International" is offered for a UK address | `acme-test-intl` | #68 |
| F5 | Payment step shows the gateway name, not the method title, so two COD methods look identical | `ACME-TEST COD` / `COD + fee` | #69 |
| F6 | `eggs/.../partials/cod.html` hard-codes `id="cod-form"`: with two COD methods every Select button submits the first, so "COD + fee" places a no-fee COD order | `ACME-TEST COD + fee` | #69 |
| F7 | A new store has no `django.contrib.sites` row, so placing an order fails ("Site matching query does not exist"). The seeder adds one; store creation should too | any new store | #70 |
| F8 | Unavailable standalone products (out of stock, allocated) show a price but no "Out of stock" label on cards | `ACME-TEST-STOCK-OUT` | #71 |

## Adding a scenario

Add a row to the tables in `apps/sandbox/scenarios.py`; seeders turn rows into ORM calls. Coverage tests fail when a new gateway package, `payments.gateway.*` registry key, attribute type or option type has no seeded scenario.

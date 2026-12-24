# Local Development

## One-command setup

```shell
make dev.setup                                   # build + start stack, wait for DB, run migrate_schemas, install themes
make dev.setup schema=<schema> email=<email>     # also populate countries, collectstatic, create superuser
```

| Target | What it does |
|---|---|
| `make dev.up` / `make dev.down` | Start (detached, with build) / stop the stack |
| `make dev.up.run` | Start in the foreground with logs |
| `make dev.collectstatic.all` | Re-upload static files for every tenant (one process per schema) |
| `make dev.wait_for_localstack` | Wait for LocalStack; fail if its init script errored |
| `make dev.themes` | Publish, install and approve every theme in `themes/`; pin stores that use `template_dir_name` (see [[Storefront Themes|Storefront-Themes]]) |
| `make dev.theme name=<theme> schema=<schema>` | Theme dev loop: save a file, reload the page |
| `make dev.import.prestashop` | Import a PrestaShop catalogue (see [[PrestaShop Import|PrestaShop-Import]]) |
| `make dev.import.wordpress` | Import a WooCommerce catalogue (see [[WordPress Import|WordPress-Import]]) |

## `.local.env`

Git-ignored; created from `.local.env.example` on first run. Both the `web` and `localstack` containers read it.

| Variable | Meaning |
|---|---|
| `LOCAL_STORAGE` | `filesystem` (default) or `s3` (LocalStack) |
| `LOCALSTACK_AUTH_TOKEN` | LocalStack token |
| `S3_CORS_ORIGINS` | Origins allowed to read the bucket cross-origin, comma-separated (default `http://localhost:8081,http://127.0.0.1:8081`) |
| `PG_HOST_PORT`, `LOCALSTACK_PORT` | Host port overrides |

Never commit `.local.env`. It holds tokens.

## LocalStack S3 (`LOCAL_STORAGE=s3`)

- `localstack/ready.d/01-create-buckets.sh` runs when LocalStack is ready. It creates the bucket and a read-only (GET/HEAD) CORS rule for the `S3_CORS_ORIGINS` allow-list.
- Browsing a tenant on another hostname? Add it to `S3_CORS_ORIGINS`, then run `docker compose up -d --force-recreate localstack`.
- Postgres data persists in a named volume. LocalStack S3 data does not persist on the free tier, so run `make dev.collectstatic.all` after LocalStack is recreated.

## Test data

`make dev.seed schema=<schema>` seeds a store with `ACME-TEST` products, stock, payment and shipping methods and users. See [[Sandbox test data|Sandbox-test-data]].

## Troubleshooting

| Symptom | Fix |
|---|---|
| `NoSuchBucket` | The init script failed: `docker logs localstack`, then recreate LocalStack |
| Font blocked by CORS policy | Add the page's origin to `S3_CORS_ORIGINS` and recreate LocalStack |
| `dev.collectstatic.all` fails | It prints the end of the failing tenant's output; a missing `.map` file means a theme references a source map that isn't shipped. Remove the `sourceMappingURL` comment |
| Storefront shows the default Oscar templates | The store has no theme: run `make dev.themes`, or allow and pin a theme for it in the platform admin (**Storefront themes**) |
| `ThemeUnavailable` / signature errors after recreating the container | The dev signing key lives in `~/.config/primzel/theme-dev-key` inside the container; run `make dev.themes` again to republish with the current key |
| `Error 1` from `dev.wait_for_localstack` | LocalStack init state is `ERROR`; see `docker logs localstack` |

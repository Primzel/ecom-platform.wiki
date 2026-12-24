# Storefront Themes

Each store's look comes from a **theme**: a folder in `themes/<name>/` with a `theme.json`, `templates/` and
`static/`. Themes are not part of the app image. They are built into signed, versioned packages, published to a
theme store, and every store is pinned to an exact version. Full reference: [docs/themes.md](https://github.com/Primzel/ecom-platform/blob/master/docs/themes.md).

## Local development

```shell
make dev.themes                          # publish, install and approve every theme; pin stores that use template_dir_name
make dev.theme name=eggs schema=<schema> # save a file in themes/eggs, reload the page (Ctrl-C to stop)
```

The dev loop signs with a per-machine key at `~/.config/primzel/theme-dev-key`, trusted only while `DEBUG` is on.
Each save publishes `<version>-dev.<n>`.

## Who does what

| Role | Where | Can |
|---|---|---|
| Platform admin | Django admin on the platform host, **Storefront themes** | Install a published version, approve or revoke it, allow a theme for a store |
| Store staff | **Dashboard > Settings > Storefront theme** | Preview an allowed version (only they see it, with a banner), make it live, go back to the previous version |

Every change is written to the audit log with names, versions, schema and user id only.

## Which theme a request gets

1. A staff member's preview, if they started one.
2. The store's pin.
3. The store's `template_dir_name` (legacy), using the newest approved version of that theme.
4. Otherwise the default templates.

## Theme store and assets

| Setting | Local default | Production |
|---|---|---|
| `THEME_STORE` | `file://<repo>/.theme-store` | `s3://bucket/prefix` or a mounted `file://` path |
| `THEME_ASSET_TARGET` | `cache` (served by Django) | nginx folder (`file://…`) or a bucket behind a CDN (`s3://…`) |

A CDN or bucket asset target needs data-residency sign-off before it is used for government or defence stores.

## Adding a theme

1. Copy an existing theme folder to `themes/<name>/` and edit `theme.json` (`name`, `display_name`, `version`, `template_tags`).
2. Load only the tag libraries listed in `template_tags`; use `{% theme_static %}` for the theme's own files.
3. Run `make dev.theme name=<name> schema=<schema>` and check the store.
4. CI builds and validates every theme on pull requests that change `themes/` or `apps/themes/`.

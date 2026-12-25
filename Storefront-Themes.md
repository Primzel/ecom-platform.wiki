# Storefront Themes

Each store's look comes from a **theme**: a folder in `themes/<name>/` with a `theme.json`, `templates/` and
`static/`. Themes are not part of the app image. They are built into signed, versioned packages, published to a
theme store, and every store is pinned to an exact version. Full reference: [docs/themes.md](https://github.com/Primzel/ecom-platform/blob/master/docs/themes.md).

Stores can also upload their own themes, reviewed by the platform: see [[Custom Themes|Custom-Themes]].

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

## Adding a new theme

You only write the templates you want to change. To find a template, the loader looks in the theme first, then the
shared `templates/` folder, then the apps. So a theme that restyles one page needs only that one file.
`themes/localhost_db` ("Classic") is the smallest example to copy; `themes/eggs` is the full one.

### 1. Create the folder

```
themes/<name>/
  theme.json
  templates/oscar/...   # only the templates you change
  static/...            # your CSS, JS, images, fonts
```

Keep the folder name the same as `name` in `theme.json`: the make targets find a theme by its folder.

### 2. Write `theme.json`

```json
{
  "schema": 1,
  "name": "acme_test_theme",
  "version": "1.0.0",
  "display_name": "ACME Test",
  "author": "Platform Team",
  "tier": "platform",
  "platform": ">=0.1,<1",
  "parent": null,
  "template_tags": ["i18n", "static", "theme_tags"],
  "preview": null
}
```

| Field | Rule |
|---|---|
| `name` | 2–50 characters: lowercase letters, digits, `_` or `-`, starting with a letter |
| `version` | Semver (`1.0.0`, `1.1.0-beta.1`). Raise it for every release: a published version can never be overwritten |
| `display_name` | What store staff see in the theme chooser |
| `tier` | `platform` for themes from the platform team, `partner` for themes signed with a vetted partner's key |
| `platform` | The platform versions the theme works with (the app's version is in `VERSION`) |
| `template_tags` | Every library your templates `{% load %}`. Each must be on the platform allow-list, `THEME_ALLOWED_TAG_LIBRARIES` in `e_store_primzel/settings/themes.py`; adding one there is a platform change |
| `parent` | Leave `null`. The field is read, but inheriting from another theme is not implemented yet |

### 3. Follow the template rules

- Use `{% load theme_tags %}` and `{% theme_static "css/site.css" %}` for files in the theme's own `static/`. Keep
  `{% static %}` for shared assets that come from the apps, such as Oscar's JavaScript.
- `templates/` may hold only `.html` and `.txt` files. `static/` may hold only CSS, JS, source maps, images
  (`.png`, `.jpg`, `.gif`, `.svg`, `.webp`, `.ico`), fonts (`.woff`, `.woff2`, `.ttf`, `.eot`) and `.less` or `.scss`.
- `{% debug %}` is not allowed, and SVGs may not contain scripts or event handlers.
- At most 5,000 files and 100 MB unpacked. Hidden files are skipped; symlinks are refused.
- Add `{% include "themes/preview_banner.html" %}` just inside `<body>` (see `themes/eggs/templates/oscar/egg-base.html`)
  so staff see the "Previewing…" banner.

### 4. Try it locally

```shell
make dev.theme name=<name> schema=<schema>
```

This publishes the theme as `<version>-dev.1`, installs and approves it, then allows it for the store and makes it live
there. Each time you save a file it publishes the next dev build: reload the storefront to see it, and press Ctrl-C to
stop. A file that breaks a rule above is reported, and nothing is published until it is fixed.

To check the package without the dev loop:

```shell
docker exec -w /src/backend com.oscar.store python3 manage.py theme build themes/<name> --out /tmp/<name>.zip
```

### 5. Ship it

1. Open a pull request. CI builds and validates every theme on pull requests that change `themes/` or `apps/themes/`.
2. After the merge, a platform operator publishes the release signed with the platform key, then installs and approves it
   in each environment (`theme publish`, `theme install`, `theme approve`; see **Operations** in
   [docs/themes.md](https://github.com/Primzel/ecom-platform/blob/master/docs/themes.md)).
3. A platform admin allows the theme for the stores that should get it (Django admin on the platform host,
   **Storefront themes**).
4. Store staff preview it and make it live at **Dashboard > Settings > Storefront theme**.

For a new version of an existing theme, raise `version` in `theme.json` and repeat steps 4 and 5; stores stay on their
pinned version until their staff make the new one live.

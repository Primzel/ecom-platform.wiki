# Custom Themes

A store on a plan with **Custom themes** can design its own storefront theme, upload it from the dashboard and make
it live. The platform checks and scans every upload, and a platform reviewer approves each version before shoppers can
see it.

This page has three parts:

1. [Developing a theme](#1-developing-a-theme): for whoever builds the theme (a store's developer or agency).
2. [Uploading and going live](#2-uploading-and-going-live): for store staff.
3. [Reviewing and approving](#3-reviewing-and-approving): for platform admins and reviewers.

Platform and partner themes, which the platform team builds and signs in CI, are covered in
[[Storefront Themes|Storefront-Themes]]. The full technical reference is
[docs/themes.md → Store themes](https://github.com/Primzel/ecom-platform/blob/master/docs/themes.md#store-themes).

## How it works

```mermaid
sequenceDiagram
    autonumber
    actor Staff as Store staff
    participant Dash as Store dashboard
    participant Worker as Platform upload worker
    actor Reviewer as Platform reviewer
    actor Shopper

    Staff->>Dash: Upload theme .zip
    Dash->>Worker: Queue the job (file kept in quarantine, never served)
    Worker->>Worker: Lint templates and JS, malware scan, sign with the store key
    Worker-->>Dash: Version is Installed (or Failed, with the problems found)
    Staff->>Dash: Preview (only the uploader sees it)
    Staff->>Dash: Submit for review
    Dash->>Reviewer: Version is Submitted
    Reviewer->>Reviewer: Read report and diffs, open sandbox preview
    alt Approve
        Reviewer-->>Dash: Version is Approved, its files are published
        Staff->>Dash: Make live
        Dash-->>Shopper: Storefront uses the new theme
    else Reject with a note
        Reviewer-->>Dash: Version is Rejected, the note is shown to staff
    end
    opt Any time after going live
        Staff->>Dash: Roll back to the previous version
    end
```

A version moves through these statuses. *Live* isn't a status: it means the store is pinned to an approved version.

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Installed: upload passes lint, scan and signing
    Installed --> Submitted: store staff submit
    Submitted --> Approved: reviewer approves
    Submitted --> Rejected: reviewer rejects with a note
    Approved --> Revoked: superuser revokes (not live) or takedown (live)
    Installed --> Archived: past the versions-kept limit
    Rejected --> Archived: past the versions-kept limit
    Revoked --> [*]
    Archived --> [*]
```

| Who | Where | What they can do |
|---|---|---|
| Store staff with **upload** permission | Dashboard → Settings → Storefront theme → **My themes** | Upload a version, preview it, submit it for review |
| Store staff with **publish** permission | Same page | Make an approved version live, roll back |
| Platform reviewer | Django admin on the platform host → **Storefront themes → Store theme reviews** | Approve or reject a version; take down a live one |
| Platform admin | Django admin on the platform host → **Subscriptions** | Switch the feature on for a plan or a store and set its limits |

## Before you start (platform admin)

Custom themes are **off** for every plan until a platform admin switches them on. Everything is in the Django admin on
the platform host.

### Switch the feature on

Either for a whole plan, in **Subscriptions → Tiers → (the tier)**, or for one store, in **Subscriptions → Tenant
entitlement overrides → Add**. Set these rows:

| Entitlement | Kind | What to set |
|---|---|---|
| Custom themes | Feature | Tick **Enabled** |
| Custom themes allowed | Limit | How many themes the store may have, e.g. `3` |
| Custom theme versions kept | Limit | Versions kept per theme, e.g. `5`. Older ones are archived |
| Custom theme upload size (bytes) | Limit | Largest zip, e.g. `5242880` (5 MB). Never more than the platform's ceiling of 25 MB |
| Custom theme uploads per hour | Limit | e.g. `10` |

A limit takes a number or **Unlimited**; leave its **Enabled** box unticked (only features are switched on or off).
Every limit defaults to 0, so with the feature on but no limits set, the store still can't upload.

The admin asks for a **note** on every change: it goes into the subscription audit log.

### Give store staff the permissions

| Permission (shown in the admin as) | Allows |
|---|---|
| *Can upload, preview and submit custom themes* | Upload, preview, submit for review |
| *Can make approved custom themes live and roll them back* | Make live, roll back |

A store's **superusers** have both automatically. For other staff, a store superuser creates a group with one or both
permissions (Django admin on the store's own host → **Groups → Add**, filter on "custom themes") and adds the staff
users to it. Staff also need dashboard access (`is_staff`) as usual.

Splitting the two lets a designer upload and test without being able to change what shoppers see.

### Give reviewers access

Platform superusers can review. To let other platform staff review, give them the permission *Can review store
themes* (Storefront themes | store theme review) on the platform host. A store's own staff can never review, even
their own store's themes.

---

## 1. Developing a theme

### What a store theme can change

A store theme changes how the **storefront** looks: layout, header, footer, home, catalogue, product, basket, search,
offers, wishlists, the customer account pages, flat pages, and most of checkout. You only write the templates you want
to change; everything else falls back to the platform's templates.

It can't change the dashboard, the Django admin, sign-in and registration, error pages or the **payment pages**: those
always come from the platform. On sign-in, checkout and payment pages your JavaScript is not loaded at all.

### Folder layout

```
acme-test-shop-theme/
  theme.json
  templates/
    layout/shop-base.html             # your own layout
    partials/shop-banner.html         # your own partials
    oscar/catalogue/browse.html       # overrides the platform's catalogue page
  static/
    css/shop.css
    js/shop.js
```

### `theme.json`

```json
{
  "schema": 1,
  "name": "acme-test-shop-theme",
  "version": "1.0.0",
  "display_name": "ACME-TEST Shop Theme",
  "author": "ACME-TEST Store",
  "tier": "store",
  "platform": ">=0.1,<1",
  "parent": null,
  "template_tags": ["i18n", "theme_tags", "product_tags"]
}
```

| Field | Rule |
|---|---|
| `name` | Lowercase letters, digits, `-` or `_`. The platform prefixes it with your store's id, so it can't clash with another store's |
| `version` | Semver (`1.0.0`, `1.1.0`, `2.0.0-beta.1`). **Every upload must be newer** than the theme's last version |
| `display_name` | What your staff see in the dashboard |
| `tier` | Must be `"store"` |
| `platform` | Platform versions the theme works with; `">=0.1,<1"` today |
| `template_tags` | Every library your templates `{% load %}` (see the list below) |
| `parent` | Leave `null` |

### Template names you may use

| You may ship | Never (refused) |
|---|---|
| `base.html`, `layout.html` | `admin/**`, `dashboard/**`, `oscar/dashboard/**` |
| `oscar/base.html`, `oscar/layout.html`, `oscar/layout_2_col.html`, `oscar/layout_3_col.html` | `registration/**` (sign-in, sign-up) |
| `oscar/partials/**` | Error pages: `400.html`, `403.html`, `403_csrf.html`, `404.html`, `500.html`, `oscar/error.html` |
| `oscar/catalogue/**`, `oscar/basket/**`, `oscar/checkout/**`, `oscar/customer/**` | Checkout payment templates (always the platform's) |
| `oscar/offer/**`, `oscar/search/**`, `oscar/promotions/**`, `oscar/wishlists/**` | |
| The four `oscar/registration/password_reset_*.html` pages | |
| `flatpages/**` | |
| Your own `theme/**`, `partials/**`, `layout/**` | |

`{% extends %}` and `{% include %}` may target your own templates and these platform ones: `base.html`, `layout.html`,
`oscar/layout.html` and `oscar/partials/*.html`.

### Tag libraries you may load

`i18n`, `l10n`, `static`, `theme_tags`, `menu_tags`, `banner_tags`, `category_tags`, `currency_filters`,
`image_tags`, `product_tags`, `purchase_info_tags`, `basket_tags`, `display_tags`, `string_filters`.

Any other library (for example `wishlist_tags`) is refused.

### Data a template can see

Product, products, category, basket, the shopper's own order and saved addresses, pagination, search form, store
settings and footer, menus, messages, `request`, `user` and `form`. Anything else renders empty. Lookups of private or
sensitive names (anything starting with `_`, `objects`, `session`, `META`, `COOKIES`, `password`, `tenant`, …) are
refused, and a template can never see another shopper's data or another store's.

### Writing templates

A layout of your own, extending the platform's:

```django
{# templates/layout/shop-base.html #}
{% extends "oscar/layout.html" %}
{% load theme_tags %}

{% block extrastyles %}
    {{ block.super }}
    <link rel="stylesheet" href="{% theme_static 'css/shop.css' %}">
{% endblock %}

{% block extrascripts %}
    {{ block.super }}
    <script src="{% theme_static 'js/shop.js' %}"></script>
{% endblock %}
```

A partial:

```django
{# templates/partials/shop-banner.html #}
{% load i18n %}
<div class="shop-banner">
    <p class="shop-banner__text">{% trans "Free delivery on orders over 50" %}</p>
    <a class="shop-banner__link" href="{% url 'catalogue:index' %}">{% trans "Browse the catalogue" %}</a>
</div>
```

A page override:

```django
{# templates/oscar/catalogue/browse.html #}
{% extends "layout/shop-base.html" %}
{% load i18n product_tags %}

{% block title %}{% if summary %}{{ summary }} | {% endif %}{{ block.super }}{% endblock %}

{% block content %}
    {% include "partials/shop-banner.html" %}
    <h1 class="shop-title">{{ summary }}</h1>
    {% if products %}
        <ol class="shop-grid">
            {% for product in products %}
                <li class="shop-grid__item">{% render_product product.object %}</li>
            {% endfor %}
        </ol>
        {% include "oscar/partials/pagination.html" %}
    {% else %}
        <p class="nonefound">{% trans "No products found." %}</p>
    {% endif %}
{% endblock content %}
```

The rules, with the reason for each:

- **Use `{% theme_static 'path' %}` for your own files** in `static/`. It points at the exact version being served
  (or, before approval, at the private preview URL). Use `{% static %}` only for platform files.
- **No inline JavaScript.** No `<script>` with a body, no `onclick=` or other `on*=` attributes, no `javascript:` links.
  Put code in a `.js` file under `static/` and load it with `<script src="{% theme_static '...' %}"></script>`.
  The storefront's Content Security Policy blocks inline scripts anyway.
- **No `<style>` blocks.** Put CSS in a `.css` file.
- **No `|safe`** in attributes or `<title>`, no `|safeseq`, no `{% autoescape off %}`. Shopper-entered text must always
  be escaped.
- **Quote every attribute** that contains template output, and build links with `{% url %}`, `{% theme_static %}` or
  `{% static %}`, not by joining strings.
- **Forms** post to a relative URL: `action="{% url '...' %}"`, `action="/..."` or empty.
- **Not allowed:** HTML comments (use `{# … #}` or `{% comment %}`), `<iframe>`, `<object>`, `<embed>`, `<template>`,
  `<noscript>`, `<textarea>`, `<base>`, `<meta http-equiv>`, `{% debug %}`, `{% ssi %}`, `{% templatetag %}`,
  the filters `pprint` and `stringformat`.
- **Don't override the `onbodyload` or `extratracking` blocks**: the platform renders them inside its own `<script>`.
- **Keep every `{% %}`, `{{ }}` and `{# #}` on one line.**
- **Size:** each template at most 512 KB and 8,192 characters per line, all templates together at most 5 MB, UTF-8 only.

### Static files

Allowed in `static/`: `.css`, `.js`, source maps, `.png`, `.jpg`, `.gif`, `.webp`, `.ico`, `.woff`, `.woff2`, `.ttf`,
`.eot`, `.less`, `.scss`.

- **No SVG files** in a store theme (an SVG can carry script). Use PNG or WebP, or an icon font.
- JavaScript may not use `eval(`, `new Function(`, `document.cookie` or `importScripts(`.
- Scripts may load only from your theme's files and the platform's static files: no CDNs or third-party script hosts.
- At most 5,000 files and 100 MB unpacked. Hidden files are skipped; symlinks are refused.

Your JavaScript runs on general storefront pages only, never on sign-in, checkout or payment pages, and never for
logged-in store staff (except the uploader, in their own preview).

### Known limits

- Start from the platform's public templates, not by copying the `eggs` theme: most of its pages load tag libraries
  a store theme may not use.
- The wishlist button can't be shown (`wishlist_tags` isn't allowed).

### Check your theme before uploading (developers with a local checkout)

Build the package (structure, file types, sizes) and run the same lint the platform runs on upload:

```bash
docker cp acme-test-shop-theme com.oscar.store:/tmp/acme-test-shop-theme
docker exec -w /src/backend com.oscar.store python3 manage.py theme build /tmp/acme-test-shop-theme --out /tmp/acme-test-shop-theme-1.0.0.zip
docker exec -w /src/backend com.oscar.store python3 manage.py shell -c "
import json, pathlib
from apps.themes.store_validate import validate_store_package
root = pathlib.Path('/tmp/acme-test-shop-theme')
manifest = json.loads((root / 'theme.json').read_text())
files = {p.relative_to(root).as_posix(): p.read_bytes() for p in root.rglob('*') if p.is_file() and p.name != 'theme.json'}
errors = validate_store_package(manifest, files)
print('\n'.join(f'{e.path}:{e.line} [{e.rule}] {e.message}' for e in errors) or 'No problems found.')
"
```

A problem is reported with its file, line and rule, for example:

```
templates/oscar/catalogue/partials/bad.html:2 [inline-script] Inline <script> blocks are not allowed. Put the code in a static .js file.
```

Without a local checkout, upload to your store and read **Problems found** (see below): the checks are the same.

### Packaging

Zip the **contents** of the folder, so that `theme.json` is at the top of the zip, not inside a folder:

```bash
cd acme-test-shop-theme && zip -r ../acme-test-shop-theme-1.0.0.zip theme.json templates static -x '.*' '*/.*'
```

The `-x` part leaves out hidden files. Without it, a zip made on a Mac carries `.DS_Store` files and the upload fails
with `package-invalid File not allowed in a theme: 'static/.DS_Store'`. (`theme build` above makes a clean zip too.)

---

## 2. Uploading and going live

### Upload

Go to **Dashboard → Settings → Storefront theme → My themes**. **Plan limits** shows how many themes, uploads per hour
and versions your plan allows, and the largest package.

![My themes: plan limits and the upload form](images/custom-themes/01-my-themes.jpg)

What happens to an upload:

```mermaid
flowchart TD
    A[Upload .zip] --> B{"Size, zip format<br/>and hourly limit"}
    B -- too large or over limit --> X[Refused at once]
    B -- ok --> C["Quarantine<br/>(never served)"]
    C --> D[Package rules and lint]
    D -- problems --> F[Failed:<br/>Problems found lists each one]
    D -- clean --> E["Malware scan<br/>(ClamAV)"]
    E -- found something --> F
    E -- scanner down --> R["Retry with backoff<br/>up to 1 hour"]
    R --> E
    R -- still down --> F
    E -- clean --> G[Sign with the store key]
    G --> H[Installed]
```

Choose the `.zip` and press **Upload**. The upload is accepted straight away and processed in the background: lint,
malware scan, signing. The **Recent uploads** table updates by itself.

![Upload accepted and queued](images/custom-themes/02-upload-accepted.jpg)

When it finishes, the upload shows **Succeeded** and the version appears under **Your theme versions** as
**Installed**. If it shows **Failed**, **Problems found** lists each problem with its file, line and rule: fix them,
raise `version` if you want, and upload again.

![Scanned and installed](images/custom-themes/03-scanned-and-installed.jpg)

Common failures:

| Rule | Meaning |
|---|---|
| `version-not-newer` | Raise `version` in `theme.json` |
| `manifest-tier` | Set `"tier": "store"` |
| `template-path` | A template name you may not ship (see the table above) |
| `tag-library` | A `{% load %}` of a library that isn't allowed |
| `inline-script`, `unsafe-output`, `dynamic-markup` | See *Writing templates* |
| `svg` | Remove the `.svg` files |
| `malware` | The scanner found something, or the file hit a scan limit. Check your build machine |

### Preview

Press **Preview** on the version. The storefront then shows that version to **you only**; shoppers still see the
live theme. There is no on-page banner on a store-theme preview yet, so to see what shoppers see, use a private
window. As the uploader you also get the theme's JavaScript; staff with only the publish
permission see the preview without it.

![Uploader's preview](images/custom-themes/05-uploader-preview.jpg)

Until the version is approved its files are served from a private, logged-in-only address, so nobody else can load
them.

### Submit for review

When you're happy, press **Submit for review**. The status changes to **Submitted**, and a platform reviewer picks it
up. You can keep previewing while you wait.

![Submitted for review](images/custom-themes/04-submitted-for-review.jpg)

If it is rejected, the status shows **Rejected** with the reviewer's note under it. Fix what the note says and upload a
new version.

### Make live

Once approved, the version shows **Approved** and a **Make live** button (staff with the publish permission).

![Approved](images/custom-themes/08-approved.jpg)

Press **Make live**: every shopper now gets the new theme.

![Made live](images/custom-themes/09-made-live.jpg)

### Roll back

**Roll back** puts the previous live version back at once. Any other **Approved** version in the list can be made
live again too: approved versions are never archived. When a new upload would go past the plan's *versions kept*
limit, the oldest **Installed** or **Rejected** versions are archived (never deleted) to make room; submitted,
approved and live versions are kept, and if nothing can be archived the upload is refused.

### New versions

Raise `version` in `theme.json`, upload, preview, submit. The live version stays live until you make the new one live.

---

## 3. Reviewing and approving

Reviewers work in the Django admin on the **platform host**, under **Storefront themes → Store theme reviews**. The
queue lists every submitted version with its store, version and when it was submitted.

![Review queue](images/custom-themes/06-platform-review-queue.jpg)

Open a version to see its review page:

![Review page](images/custom-themes/07-platform-review-detail.jpg)

```mermaid
flowchart TD
    Q[Version in the review queue] --> S{Malware scan clean?}
    S -- no --> RJ[Reject with a note]
    S -- yes --> T{"Templates and JS diffs<br/>look right?"}
    T -- no --> RJ
    T -- yes --> P{"Sandbox preview:<br/>pages render and work?"}
    P -- no --> RJ
    P -- yes --> AP[Approve]
    AP --> L[Store staff can make it live]
    L -. problem found later .-> TD["Take down now:<br/>stores move back, version revoked"]
    RJ --> N[Staff see the note and upload a fixed version]
```

### What to check

The page shows:

- **Store schema, version, uploader's user id** and the package's **SHA-256**.
- **Review report**: lint findings (an upload with errors never reaches review, so this is normally empty) and the
  **malware scan** result.
- **Diffs** against the store's last approved version ("every file is new" for a first version). If the report says it
  was truncated, check the full package before approving.
- **Open sandbox preview**: a 15-minute link that renders the theme on the review sandbox store, which holds synthetic
  ACME-TEST data only. No real store or shopper data reaches a reviewer.

Checklist:

1. **Malware scan** says *Clean*.
2. **Templates**: read the diffs. Look for text or links that don't belong to the store, hidden elements, fake sign-in
   or payment forms, links to other sites asking for details, and content that breaks your acceptable-use policy.
3. **JavaScript**: read every `.js` file in the diff. The lint already refuses `eval`, cookies and external scripts;
   look for what it can't judge: sending data to third-party hosts (`fetch`, `XMLHttpRequest`, `navigator.sendBeacon`,
   images with query strings), reading form fields, key logging, redirecting the shopper, opening new windows,
   obfuscated or minified code with no source.
4. **Sandbox preview**: open it and click through home, catalogue, a product, basket and checkout. Pages should render
   and work; checkout and payment pages always use the platform's templates.
5. **Styles**: nothing that covers or imitates platform pieces (cookie banners, payment buttons, sign-in forms).

### Approve

Press **Approve**. The version becomes **Approved** for that store only, its static files are published, and the
store's staff can make it live. The decision, your user id and the time are written to the audit log.

### Reject

Write a **Rejection note** (required: the store's staff see it on their *My themes* page, so say what to fix and don't
paste anything you wouldn't show them) and press **Reject**. The version's files are removed.

### Revoke or take down

- **Revoke** an approved version that no store has live yet, if you find a problem after approving: platform
  superusers only, in **Storefront themes → Theme versions**, select it and run **Revoke selected versions**. Its files
  are removed. A version that is live can't be revoked this way: take it down instead.
- **Take down now** (with a reason, for example an incident ticket id) on a version that is **live**: every store
  pinned to it moves back to its previous approved theme, or to the platform templates, at once; the version is
  revoked and its files removed. The same from the command line, on the public schema:

  ```bash
  python3 manage.py theme takedown --version <version id> --reason "<ticket id>"
  ```

  Record the time in the incident ticket.

---

## Security and isolation

- Uploads wait in a quarantine that is never served, and are linted and scanned before anything is stored. A scanner
  outage never lets an upload through: the job waits and retries for up to an hour, then fails.
- Each version is signed by the platform; the store key can sign only store themes, never platform or partner ones.
- A store theme is only ever used by the store that uploaded it, and its templates can't read another store's data,
  another shopper's data or platform settings.
- The storefront's Content Security Policy on a store theme is always enforcing, allows only the files of the exact
  version being served, and blocks store JavaScript on sign-in, checkout and payment pages and for logged-in staff.
- Every step (upload, scan, submit, approve, reject, make live, roll back, take down) is written to the audit log with
  names, versions, schema and user ids only: never file contents.

## Also see

- [[Storefront Themes|Storefront-Themes]]: platform and partner themes, the theme store, dev loop
- [docs/themes.md → Store themes](https://github.com/Primzel/ecom-platform/blob/master/docs/themes.md#store-themes):
  every lint rule, setting, deployment and offboarding step
- Design and decisions: [issue #87](https://github.com/Primzel/ecom-platform/issues/87); implementation:
  [PR #90](https://github.com/Primzel/ecom-platform/pull/90)

# LaundryIQ Shop - Agent Context

> Shopify Liquid theme for shop.laundryiq.app
> This repo root matches Shopify's required theme structure.

---

## What This Is

A minimal Shopify theme for selling the LaundryIQ Smart Plug.

Shopify will eventually auto-deploy from this repo via GitHub integration:

- `dev` is the active working branch
- `main` is reserved for the future Shopify-connected production branch
- Do NOT merge broken Liquid into `main` once Shopify is connected

This repo is also mounted as a git submodule in `LaundryIQ-Website/apps/shop/`.

## Shopify Theme Structure

```
assets/       ← CSS, JS, images (Shopify CDN-hosted)
config/       ← settings_schema.json, settings_data.json
layout/       ← theme.liquid (main wrapper)
sections/     ← Reusable page sections
snippets/     ← Reusable HTML fragments
templates/    ← Page templates (product.json, collection.json, etc.)
locales/      ← Translation strings (en.default.json)
```

## MVP Products

Single product: **LaundryIQ Smart Plug** (~$49.99)

Variants:
- NEMA 5-15 (120V washer)
- NEMA 14-30 (240V dryer)

## Key Design Rules

**Brand colors:**
- Page background: `#0b1120`
- Surface (cards): `#131c2e`
- Primary: `#0DA6E7` (or gradient `#0DA6E7 → #06CBD5`)
- Text primary: `#f0f4f8`
- Text secondary: `#94a3b8`
- Borders: `#2a3d5c`

**Other rules:**
- Dark mode only for MVP
- Guest checkout only — no customer accounts
- "Set up your device" CTA links to `portal.laundryiq.app`
- Fonts: system fonts via `font_url` filter + Shopify CDN, or self-hosted woff2 via `assets/`. Follow `font-display: swap` to avoid FOIT. Limit to max 2 weights.

## Pages

Based on `../../Planning/LaundryIQ-UI-Mockup/02-shop/`:

| Template | Purpose |
|---|---|
| `templates/index.json` | Shop home / product grid |
| `templates/product.json` | Smart Plug detail page |
| `templates/cart.json` | Cart page |
| `layout/theme.liquid` | Header + footer wrapper |

## Liquid Conventions

- No inline `<style>` blocks — use `assets/laundryiq.css`
- No inline `<script>` — use `assets/laundryiq.js`
- Use Shopify settings (`config/settings_schema.json`) for any admin-editable content
- Always use `{{ 'style.css' | asset_url | stylesheet_tag }}` pattern

## Shopify Theme Development Guide

### Architecture: Online Store 2.0

All themes must use Online Store 2.0 architecture:
- **JSON templates** (`templates/*.json`) — list which sections appear on a page. Merchants can reorder sections via theme editor. Up to 25 sections per template.
- **Sections** (`sections/*.liquid`) — modular page building blocks with Liquid + schema. Each section must have a `{% schema %}` block with `name` and `presets` to be addable via theme editor.
- **Snippets** (`snippets/*.liquid`) — reusable Liquid fragments, included via `{% render 'snippet-name' %}` (not `{% include %}` — deprecated).
- **Layout** (`layout/theme.liquid`) — wraps all pages; add `{{ content_for_header }}` and `{{ content_for_layout }}`.

### Images: Always Use Shopify CDN Filters

**Never hard-code image URLs.** Product images are hosted on Shopify's CDN. Use Liquid filters:

```liquid
<!-- For product images (served by Shopify CDN) -->
{{ product.featured_image | image_url: width: 800 }}
{{ product.featured_image | image_url: width: 400 | image_tag }}

<!-- Responsive srcset -->
<img
  src="{{ product.featured_image | image_url: width: 800 }}"
  srcset="{{ product.featured_image | image_url: width: 400 }} 400w,
          {{ product.featured_image | image_url: width: 800 }} 800w,
          {{ product.featured_image | image_url: width: 1200 }} 1200w"
  alt="{{ product.featured_image.alt | escape }}"
  loading="lazy"
>

<!-- For static assets in themes/assets/ folder -->
{{ 'logo.svg' | asset_url }}
{{ 'style.css' | asset_url | stylesheet_tag }}
{{ 'main.js' | asset_url | script_tag }}
```

### Fonts

**Option 1: Shopify system fonts** (recommended for performance)

```liquid
<!-- In layout/theme.liquid or a section -->
{%- assign body_font = settings.type_body_font -%}
{%- assign heading_font = settings.type_header_font -%}

{{ body_font | font_face }}
{{ heading_font | font_face }}
```

**Option 2: Self-hosted fonts** (upload woff2 to `assets/`)

```css
@font-face {
  font-family: 'YourFont';
  src: url({{ 'your-font.woff2' | asset_url }}) format('woff2'),
       url({{ 'your-font.woff' | asset_url }}) format('woff');
  font-display: swap;  /* Prevent FOIT, allow FOUT */
  font-weight: 400;
}
```

**Never use `@import url(https://fonts.googleapis.com/...)` in Shopify themes.** Self-host fonts via `assets/` and reference via `asset_url`.

FOUT/FOIT for LaundryIQ shop: use `font-display: swap` and limit to 2 font weights. For the LaundryIQ brand (dark, technical, engineering), system fonts are perfectly acceptable and eliminate font loading entirely.

### JavaScript

- Add `type="module"` to scripts for ES module support
- Re-execute code on `shopify:section:load` (dynamic section injection):

```javascript
document.addEventListener('shopify:section:load', function(event) {
  // Re-init your component for the freshly loaded section
});

document.addEventListener('shopify:section:unload', function(event) {
  // Clean up listeners to prevent memory leaks
});
```

### Theme Check

```bash
shopify theme check    # Lint before every push
```

Common checks to pass:
- `AssetSizeCSS` — keep CSS < 100KB
- `AssetSizeJavaScript` — keep JS < 10KB per file
- `CdnPreconnect` — don't add redundant Shopify CDN preconnects
- `DeprecatedFilter` — don't use `{% include %}` (use `{% render %}`)
- `AssetPreload` — preload critical assets using Liquid

### Local Development

```bash
shopify theme dev --store your-store.myshopify.com
# Previews locally, hot-reloads on save
```

## Key Resources

- [Shopify theme architecture](https://shopify.dev/docs/storefronts/themes/architecture)
- [Liquid reference](https://shopify.dev/docs/api/liquid)
- [Sections best practices](https://shopify.dev/docs/storefronts/themes/architecture/sections/best-practices)
- [JSON templates](https://shopify.dev/docs/storefronts/themes/architecture/templates/json-templates)
- [asset_url filter](https://shopify.dev/docs/api/liquid/filters/asset_url)
- [font_url filter](https://shopify.dev/docs/api/liquid/filters/font_url)
- [Liquid code examples](https://shopify.github.io/liquid-code-examples/)
- [Theme Check checks reference](https://shopify.dev/docs/storefronts/themes/tools/theme-check/checks)
- [GitHub integration for themes](https://shopify.dev/docs/storefronts/themes/tools/github)

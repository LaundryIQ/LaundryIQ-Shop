# LaundryIQ Shop

Shopify Liquid theme repo for `shop.laundryiq.app`.

## Status

This repo is intentionally being prepared **before** the public store exists.

- `dev` is the working branch for theme development
- `main` is reserved for future Shopify GitHub integration
- No public Shopify connection is configured yet

## Structure

Standard Shopify theme structure:

- `assets/`
- `config/`
- `layout/`
- `sections/`
- `snippets/`
- `templates/`
- `locales/`

## Development

Use Shopify CLI for local development when the store exists:

```bash
npm install -g @shopify/cli @shopify/theme
shopify theme dev --store your-store.myshopify.com
```

This repo is mounted in the main monorepo as the `apps/shop` git submodule.

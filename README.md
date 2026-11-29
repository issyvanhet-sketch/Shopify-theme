# CNTDR Protocol – Shopify OS 2.0 theme (base)
Required navigation menus (Shopify admin > Navigation): main-menu, footer-shop, footer-learn, footer-company, footer.
Pages used by 404 quick links: /pages/science, /pages/quality, /pages/faq, /pages/contact.

## Fonts (self-hosted, add these files to assets/)
Instrument Serif (the designs use regular only, no italic):
- instrument-serif-400.woff2

Space Grotesk:
- space-grotesk-400.woff2
- space-grotesk-500.woff2
- space-grotesk-700.woff2

They are loaded via @font-face in assets/base.css.liquid (font-display: swap); the layout preloads the 400 files.
Note: the stylesheet is `base.css.liquid` so Shopify can resolve the font URLs; it is still referenced as `base.css`.

## Price rule (for all next rounds)
Product page and cart always show prices from the product/variant/selling plan (`variant.price`, `selling_plan_allocation.price`), never from theme settings.
Prices in theme settings are for marketing copy only.

Font files are included (Latin subset, from Fontsource). Both fonts are licensed under the SIL Open Font License 1.1, which allows self-hosting and commercial use.

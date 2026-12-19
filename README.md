# Ecom CSV Fixer

Find and fix what blocks a Shopify product CSV import — before the import fails.

**Website: [ecomcsvfixer.com](https://ecomcsvfixer.com)**

Ecom CSV Fixer is a browser-based checker for Shopify product CSVs. It catches
the rows that make Shopify reject a file or silently skip products, and explains
each issue with the official Shopify rule it comes from.

Your CSV is processed entirely in the browser — the file never leaves your device.

## What it checks

- 60+ validation rules for Shopify product CSVs, each tied to Shopify's official documentation
- Missing handles (`Handle` column) and two products sharing one handle
- Duplicate SKUs across variant rows
- Prices with currency symbols or stray characters
- Curly quotes and broken CSV quoting
- Variant rows without options, missing option names
- Image URLs that are not full URLs
- Barcode / Barcodes column conflicts
- Custom fulfillment rows

## Guides

- [Shopify CSV import guide](https://ecomcsvfixer.com/guides/shopify-csv-import-guide)
- [Shopify product CSV template](https://ecomcsvfixer.com/shopify-product-csv-template)
- [Shopify CSV file format](https://ecomcsvfixer.com/shopify-csv-format)
- [Common Shopify CSV import errors](https://ecomcsvfixer.com/shopify-csv-import-errors)
- [How to convert a supplier CSV to Shopify](https://ecomcsvfixer.com/guides/supplier-csv-to-shopify)

## Pricing

Free for files up to 100 rows. Day Pass $3.99 (24 hours), Pro $5.99/mo, Advanced $9.99/mo.

---

This repository is the public README for the product. The app itself is not open source.

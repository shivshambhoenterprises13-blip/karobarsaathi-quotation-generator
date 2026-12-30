# KarobarSaathi Quotation Generator

Free standalone GST quotation/estimate generator for Indian small businesses.

## What's included
- `tool/index.html` — single-file tool, no dependencies, works fully offline.
- `wp-plugin/karobarsaathi-quotation-generator/` — WordPress plugin, shortcode `[ks-quotation-generator]`.
- `tests.md` — manual test cases.

## Features
- Business & client details (name, phone, address, GSTIN optional)
- Dynamic line items (description / qty / rate) with live amounts
- GST at 0/5/12/18/28% — CGST+SGST (intra-state) or IGST (inter-state)
- Itemized estimate with subtotal, tax split, grand total
- Print-friendly quotation via `window.print()` with a dedicated print stylesheet
- Explicitly an ESTIMATE/quotation — not a tax invoice; no invoice numbering

## Usage
- **Standalone:** open `tool/index.html` in any browser.
- **WordPress:** copy the plugin folder into `wp-content/plugins/`, activate, add `[ks-quotation-generator]` to any page/post.

## Privacy
All calculations run in the browser (vanilla HTML/JS). No data is sent to any server, no cookies, no tracking, no external APIs or CDNs.

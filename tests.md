# Quotation Generator — Manual Test Cases

Open `tool/index.html` in any browser (works offline).

## Happy path
1. Business "Sharma General Store", client "Ramesh Traders", add item "Rice 25kg" qty 10 rate 1400, GST 5% CGST+SGST → Generate.
   - Expected: subtotal ₹14,000; CGST ₹350 + SGST ₹350; grand total ₹14,700.
2. Switch GST type to IGST at 18% → single IGST row of 18% on subtotal.
3. GST 0% → tax rows show ₹0.00 (or only grand total reflects subtotal).
4. Print button → window.print() opens; only the quotation preview prints (inputs hidden via print CSS). Preview shows "QUOTATION / ESTIMATE", date, From/To boxes, itemized table, totals, disclaimer note.

## Edge cases
5. Empty business or client name → alert, nothing generated.
6. Qty or rate left blank/invalid (letters, negative) → validation alert.
7. All-empty extra item rows are ignored; at least one described item required.
8. Delete (✕) an item row → row removed, amounts recalc.
9. "+ Add item" → new blank row; live amount column updates as you type.
10. Client name containing `<script>` or HTML → rendered escaped in preview (no injection).
11. Large numbers (e.g. rate 999999.99) → formatted with Indian digit grouping (en-IN).
12. GSTIN/phone/address optional → omitted cleanly when blank.

## WP plugin
13. `[ks-quotation-generator]` on a page → form + preview render; Generate works; Print produces clean output.
14. Two instances on one page → independent item lists and previews.

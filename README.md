# GENE — Offline Grocery Store Management

GENE is a single-user grocery management application built with plain HTML, CSS and JavaScript. It has no framework, CDN, server, network dependency or build step.

## Run it

1. Extract the ZIP (if downloaded).
2. Open `gene/index.html` in Chrome, Edge or Firefox.
3. On first launch, create a username and password. On later launches, sign in with those credentials.
4. Open **Settings** to set the shop name, language, expiry warning and low-stock defaults.
5. Add suppliers and products, then use **Inventory → Record Purchase** to add opening stock and dated batches.

All records are stored in the browser's `localStorage` on that device. The app works offline. Use **Settings → Backup Data** regularly to download a JSON backup. Restore it from the same section. Clearing browser site data can erase the local database, so keep backups somewhere safe.

## Suggested first-use sequence

1. Add suppliers.
2. Add products and choose the selling unit (Box, Weight/kg or Piece).
3. Record supplier purchases with quantity, cost and optional expiry date. Each purchase creates a separate batch.
4. Add customers.
5. Create sales in Billing. Pending sales require a customer. Enter a partial amount received if applicable.
6. Use Payments to record later instalments. Use the receipt view to print or download a text receipt.

## Business rules

- Money is stored as integer paisa to avoid floating-point currency rounding.
- Box and Piece quantities must be whole numbers; Weight/kg accepts decimals.
- Sales are blocked if available, non-expired stock is insufficient.
- Stock is consumed from the earliest-expiring batch first. Batches without expiry are consumed after dated batches.
- Expired batches are not sold. Expiry warnings use the configured number of days (default 15).
- Product low-stock limits default to 2 boxes, 5 kg and 6 pieces. Each product can have its own limit.
- Cancelling a sale restores its exact stock batch allocations. Cancelled sales are excluded from balances and reports; receipts remain in the stored history marked cancelled.
- Product edits do not alter historical sale line snapshots.
- Supplier purchases add stock and create an amount owed. Supplier payments reduce that balance.

## Notes and limitations

- The login is a basic local screen lock for one user, not strong security. The password is stored as a lightweight hash in browser storage. Anyone with access to the browser profile or developer tools may inspect or change local data. Do not use this as a secure multi-user or regulated accounting system.
- Data is local to the browser profile and does not sync between devices.
- The receipt Download action saves a plain-text receipt file; Print opens the browser print dialog. A physical printer is not required to download.
- The shop logo can be selected in Settings and is stored locally; the current interface does not yet place the logo on receipts.
- Browser file permissions, printing, and download behavior depend on the browser. Use a modern desktop browser for the most reliable experience.
- Sample data is optional and can be removed with **Clear all business data**. That action is destructive and asks for confirmation.

## Files

- `index.html` — application entry point
- `styles.css` — responsive styling
- `js/app.js` — pages, workflows and business rules
- `js/storage.js` — local persistence adapter (isolated for future sync replacement)

# Changelog

What changed in each A1ERP POS version. Newest first.

## 1.11.43 — 2026-12-22

- **Expenses sync as soon as they are saved.** Saving an expense now sends it to the server at once instead of waiting for the next sync cycle or Sync Now. Offline, it still waits and is sent later.
- **The approval table updates by itself.** A new expense appears under "Expenses waiting for approval" once it has synced, without leaving the Expenses tab.

## 1.11.42 — 2026-12-01

Rolls up 1.11.36–1.11.42. Needs the matching `pos_offline` server update for the new screens.

- **Two restaurants on one POS Profile.** Restaurant picker on purchases and expenses; per-restaurant closing figures on the closing slip; price edits go to the restaurant's price list; optional one slip per restaurant.
- **Material requests** submit a Sales Order, can reuse a past request, show UOM, rate, line totals and a grand total.
- **Stock Count** has a UOM column.
- **Reports** can be printed, saved as PDF or CSV.
- **Delivery** is its own line on the slip and is not split across restaurants.
- **Closing** warns about pending expenses; the item-movement slip and closing slip follow the app language.
- **Windows startup recovery** after an in-place upgrade (unreadable or off-screen window is reset).

## 1.11.35 — 2026-11-18

- **Till logs are kept and sent to your server.** The app now writes its log to `%APPDATA%\pos-desktop\logs\` (14 days) and every 2 minutes sends new lines to the till's own server, without needing a working sign-in, so a disabled user or a wrong saved password can still be diagnosed remotely. Passwords, cookies and tokens are removed before anything is written. The server needs the matching `pos_offline` update; until then lines wait on the PC and are sent later.

## 1.11.34 — 2026-11-18

- **Sync button works after a restart.** When the app reopened a saved session, pressing Sync could show "Sync processor not available" while the header said connected, so invoices stayed unsent. Sync now reconnects with the saved password. If no password was saved ("Remember me" off), the app says "Sign in again" and returns to the login screen.

## 1.11.33 — 2026-11-17

- **Sync resumes after an offline sign-in.** If the till signed in while the server was unreachable, invoices stayed unsent until an hourly check, which could block closing the shift. The app now retries every minute and sends the queued invoices as soon as the server is back. If the server rejects the saved password, it stops retrying so the account is not locked.

## 1.11.32 — 2026-11-09

- **Faster first start.** On a new install the app no longer downloads the data again and again while it starts, and no longer fetches each POS Profile separately. Against the test server, Sign In to the opening screen went from almost 10 minutes to under a minute.
- **Settings shows the installed version** next to Check for update (it showed "-").
- **More reliable update check.** The check reads the latest version in one request, so a GitHub timeout is less likely to stop it. Errors are now one short line instead of a long technical message. Takes effect from the next update after 1.11.32.
- With the matching `pos_offline` server update, each till downloads only the POS Profiles its user may use.

## 1.11.31 — 2026-11-08

- **Setup wizard connection test fixed.** On a new install, Test Connection always said "Connection failed: server not reachable", even when the server worked in the browser. It now checks the server correctly.

## 1.11.30 — 2026-11-08

- **Check for update in Settings.** The update button is now on the Settings page (Store tab), with the current version and download progress.
- **Simpler first-time setup.** The setup wizard no longer asks for an API Key and Secret, and no longer runs a separate initial sync. Enter the server address, test that it responds, then sign in with your A1ERP username and password; the data downloads after sign-in.
- **Arabic.** Screens that still showed English in Arabic mode are now translated: Settings, Reports, Products, POS Profile, Item Display Names, setup wizard, login, sale screen, closing and customer screens. Dates still show English month names.

## 1.11.29 — 2026-11-07

- **Purchases create Purchase Invoices.** A purchase from the app now creates a standard Purchase Invoice with Update Stock, one per supplier. A paid purchase is a cash purchase from the shift and is deducted from the expected cash at closing, like expenses; unpaid purchases stay owed to the supplier.
- **Stock Count creates a Stock Reconciliation directly.** Only items whose count differs from the system go in, at the count's date and time.
- **Add stock at closing.** On Qty Sync Failures each item has an **Add stock** button. It opens Purchases with the item, missing quantity and warehouse filled in (or Stock Count when the item can't be purchased). Once it syncs, the failed invoices are retried automatically.
- **Closing summary** shows cash purchases next to cash expenses.
- Closing no longer requires a Purchase Direct Entry; `purchase_direct` is no longer needed by the app.
- Needs the matching `pos_offline` server update.

## 1.11.28 — 2026-11-07

- **Two restaurants in one POS Profile.** A tab per restaurant on the sale screen; each line uses its restaurant's warehouse, cost center and price list, and the closing is split by restaurant.
- **Prices tab.** Edit selling prices from the app, with a maximum change percent and a change history.
- **Expenses tab.** Cash expenses with a receipt photo; amounts above the limit wait for approval in the app; approved cash expenses are deducted from the closing cash.
- **Purchases and Stock Count tabs.** Buy from an outside supplier into the branch warehouse; count stock and reconcile only the changed items.
- **Material Requests tab.** Request materials from the main kitchen and follow their status.
- **Reports tab.** Sales, closings, item movement, purchases, expenses, stock movement and stock balance, with today's summary, print and export.
- **App version on opening and closing.** Each shift records the app version that opened and closed it.
- **Restart fix.** The app closes fully and reopens without Task Manager; after a restart without "Remember me" it asks you to sign in again instead of reporting "offline".
- **Closing with stock shortages.** After the missing stock is added, Sync Now and the new **Retry failed invoices** button resend the invoices so the shift can close.
- **Fixes.** Cashier roles now load, so the new tabs appear for non-admin users; the camera works on Windows for receipt photos and the barcode scanner; the new pages match the app's design; messages say A1ERP.

## 1.11.27 — 2026-10-20

- **Search printer routing lists.** Find Items and Item Groups using the search
  box. Existing selections stay selected when hidden by the search.
- **Check for updates from Settings.** Settings → System now shows the current
  app version and a **Check for update** button, with download progress and
  update status.

## 1.11.26 — 2026-10-17

- **Checkbox selection for printer routing.** Select Items and Item Groups by
  checking their boxes, without holding Ctrl/Cmd. Each selection can be removed
  independently; saved selections and printing rules are unchanged.

## 1.11.25 — 2026-10-17

- **Printer item routing.** Each printer can include multiple Items and Item
  Groups. An item prints when either its code or its group matches. With no
  selections, the printer prints all items.
- **No empty tickets.** Printers with no matching items receive no print job,
  including automatic printing and receipt reprints.
- **Existing settings stay compatible.** Saved kitchen exclusions keep working
  until you explicitly change that printer's item routing.
- **Startup fix.** Fixed an updater-loading error that could prevent the
  packaged app window from opening.

## 1.11.24 — 2026-10-10

- **Automatic updates.** On startup the app checks for a new version and offers
  **Update / Later**. Update downloads, installs, and restarts the app. This
  version must be installed by hand once; later versions arrive through the app.
- **No setup wizard when the local database fails to open.** The app shows a
  Retry screen (English and Arabic) instead, and waits up to 60 seconds for a
  large database to open.
- **Local cleanup.** On startup, synced invoices and closings older than 7 days
  are removed from the PC. Failed, pending, or unsynced records and the current
  opening are never removed. A return against an invoice older than 7 days will
  not find that invoice locally.

## 1.11.23 — 2026-08-30

- A sale rejected because the login session expired is now retried instead of
  being parked as permanently failed.

## 1.11.22 — 2026-08-30

- Failed syncs now show the server's actual reason instead of a bare
  "FORBIDDEN" style error.

## 1.11.21 — 2026-08-30

- Faster invoice sync: fewer server round-trips per invoice, and clearer sync
  error messages.

## 1.11.20 — 2026-08-29

- When the server is down, checkout switches to offline immediately instead of
  hanging for about two minutes; startup no longer hangs either.
- The server address is saved correctly for offline invoices, and setup stays
  on the connection step if saving settings fails.
- Windows build fix for the local database module.

## 1.11.18 — 2026-08-08

- POS closing completes without waiting for the receipt to print.
- A closed POS opening can no longer be reused for new sales.

## 1.11.16 — 2026-08-05

- POS closing captures a diagnostic snapshot and uploads it in the background,
  retrying until it succeeds.
- A POS closing interrupted on the PC resumes the existing attempt instead of
  starting a new one.
- Packaging, sign-in security, and conflict-resolution shutdown fixes.

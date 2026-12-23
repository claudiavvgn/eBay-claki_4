# eBay Live Tracker – claki_4

A private tracker for eBay Live auction wins and eBay selling: every order, every item (multipacks and wheel spins split out), received checkboxes, plans, check flags, notes and listings.

- `index.html` – the whole site (static, no build step)
- `config.js` – Supabase project URL + publishable key
- Database setup (tables, security rules, data) is run in the Supabase SQL Editor and is not kept in this repo, so your order data never sits in GitHub.

Data lives in Supabase (`orders`, `items`, `listings`, `settings`). Only signed-in users can read or write, and new sign-ups are turned off.

## Editing
- Every field can be edited in the table – changes save on their own. Enter saves and moves down; Esc cancels.
- ⋯ opens the full record: all fields, the order's other items, move to another order, split a multipack into separate items, duplicate, delete, create a listing.
- Tick rows to change many at once (received, category, plan, check flag, notes, status, delete). Shift-click ticks a range.
- ＋ Item / ＋ Order / ＋ Listing add new records. "Split cost evenly" re-divides an order's total across its items; ⚠ marks orders whose item costs don't add up.
- ↶ Undo (or Ctrl/Cmd+Z) reverses changes one step at a time, including deletes.
- ⚙ Lists edits the dropdown choices (categories, plans, check flags, listing statuses, winner checks); renaming a value renames it everywhere.
- Columns hides/shows columns; Export CSV downloads what's on screen. Clicking a stat or a number on By Category filters to those items.

Est. cost = each order's total (bid + shipping + tax) split evenly across that order's items.

## Selling tab
Active / Sold / All buttons switch the view and show only the columns that matter for it. Your eBay listings (draft, active, sold, …) with price, views/watchers, sale price, fees, ad fee, shipping label and earnings. Earnings fill in automatically (sale + buyer shipping − fees − ad fee − label) until you type your own. A listing links to the tracker item it came from, so profit = earnings − that item's Est. cost; otherwise enter your own cost. Items with Plan = Sell that have no listing yet are listed at the bottom with a "Create listing" button.

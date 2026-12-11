# eBay Live Tracker – claki_4

A private tracker for eBay Live auction wins: every order, every item (multipacks and wheel spins split out), received checkboxes, plans, check flags and notes.

- `index.html` – the whole site (static, no build step)
- `config.js` – Supabase project URL + publishable key
- Database setup (tables, security rules, data) is run once in the Supabase SQL Editor and is not kept in this repo, so your order data never sits in GitHub.

Data lives in Supabase (`orders` and `items` tables). Only signed-in users can read or write; turn off new sign-ups in Supabase after creating your login.

Est. cost = each order's total (bid + shipping + tax) split evenly across that order's items.

## Selling tab
`listings` table: your eBay listings (active, sold, unsold) with price, views/watchers, sale price, fees, ad fee, shipping label and earnings. A listing can point back to the tracker item it came from (`source_order` + `source_unit`) so profit = earnings − that item's Est. cost; otherwise enter your own cost. Items with Plan = Sell that have no listing yet are listed at the bottom of the tab.

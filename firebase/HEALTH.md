# Apple Health: the "Daybook Moved" Shortcut

A web app can't read Apple Health, so a Shortcut reads it and sends the numbers to your worker.
Your existing Shortcut keeps working as it is. Adding the fields below makes the burn figure more accurate.

**First:** Cloudflare -> your `daybook-siri` worker -> Edit code -> paste `siri-worker.js` -> Deploy.
Open the worker's address in a browser. It should say version `2026-12-22 check-1`.

## What to send

POST to `https://YOUR-WORKER.workers.dev/active`, header `x-log-token: YOUR LOG_TOKEN`, JSON body:

| Field | What it is | Needed? |
|---|---|---|
| `active` | Today's Active Energy so far | yes |
| `date` | Today, as `yyyy-MM-dd` | yes |
| `yesterday_active` | Yesterday's whole Active Energy | recommended |
| `yesterday_resting` | Yesterday's whole Resting Energy | recommended |
| `weight_lb` or `weight_kg` | Your latest weigh-in | optional |
| `weight_date` | The day of that weigh-in, as `yyyy-MM-dd` | with a weight |

Yesterday matters because the last time you ran it yesterday was probably hours before midnight.
Resting energy replaces the height-and-weight formula once three days have arrived.

## Adding the new fields

In the Shortcuts app, edit "Daybook Moved". Above **Get Contents of URL**, add:

1. **Find Health Samples** where Type is *Active Energy* and Start Date *is in the last 2 days*.
   Group By *Day*, Sort by *Start Date*, Order *Latest First*, Limit off.
   That gives one total per day: today first, then yesterday.
   Then **Get Item from List** -> *Item At Index* -> 2. Its **Value** is `yesterday_active`.
2. The same two actions again with Type *Resting Energy*. That's `yesterday_resting`.
3. **Find Health Samples** where Type is *Weight*, sorted by Start Date, *Latest First*, Limit 1.
   Its **Value** is the weight. Its **Start Date**, through **Format Date** (custom, `yyyy-MM-dd`), is `weight_date`.
4. Add each as a field in the JSON body of **Get Contents of URL**.

Wording differs a little between iOS versions.

**Check it once.** Compare yesterday's number in Daybook with yesterday's Move ring in the Fitness app.
If Daybook's is clearly higher, the Shortcut is adding iPhone and Watch samples together: make sure
Group By is set on the Find Health Samples step, or add a filter where Source is your Watch.

## Running it by itself

Shortcuts app -> Automation -> New -> pick a trigger -> run "Daybook Moved", set to **Run Immediately**.

iOS keeps Health data locked while the phone is locked, so a fixed time of day often fails.
Pick something that happens with the phone unlocked in your hand, such as opening an app you use every day.
**Update from Health** in Daybook still works whenever you want it.

# Apple Health: the "Daybook Moved" Shortcut

A web app can't read Apple Health, so a Shortcut reads it and sends two things to your worker:
today's active calories and today's date. That's all Daybook needs. It works out resting energy
from your height and weight, and fills in the part of the day not read yet from your usual figure.

## The Shortcut: five actions

Easiest is a new Shortcut. Delete or rename the old one, then name this one exactly `Daybook Moved`.

1. **Find Health Samples**: Type is *Active Energy*, Start Date is *today*.
   Under Show More, Group By *Day*, and Unit *kcal* if it offers one.
2. **Calculate Statistics**: *Sum* of the Health Samples.
3. **Format Date**: *Current Date*, Date Format *Custom*, format string `yyyy-MM-dd` (capital MM).
4. **Get Contents of URL**: `https://YOUR-WORKER.workers.dev/active`. Under Show More:
   - Method: *POST*
   - Headers: `x-log-token` = your LOG_TOKEN
   - Request Body: *JSON*, with two **Text** fields:
     - `active` = the *Statistics* result from step 2
     - `date` = the *Formatted Date* from step 3
5. **Show Notification**: *Contents of URL*.

Wording differs a little between iOS versions.

## Check it once

Run it from the Shortcuts app and allow what it asks for. The notification should say
"Moved: 412 active calories for 2026-12-22."

| It says | Fix |
|---|---|
| That shortcut isn't allowed to update your log | The `x-log-token` header doesn't match LOG_TOKEN |
| That didn't look like a calorie number | Step 2's result isn't in `active`, or Health has nothing for today |
| The date needs to be yyyy-MM-dd | The format string in step 3 |
| Daybook Siri logger is running | Method is still GET, and the address is missing `/active` |
| POST {"active": number, ...} here | Method is still GET |

Then compare the number with today's Active Energy in the Health app. If Daybook's is clearly higher,
two devices are being added together: check Group By, or add a filter where Source is your watch.
If Health itself is lower than your watch's own app, the watch isn't passing everything on, and the
Shortcut can't fix that.

## Running it by itself

Shortcuts app -> Automation -> New -> pick a trigger -> run "Daybook Moved", set to **Run Immediately**.

iOS keeps Health data locked while the phone is locked, so a fixed time of day often fails.
Pick something that happens with the phone unlocked in your hand, such as opening an app you use every day.
**Update from Health** in Daybook still works whenever you want it.

## Optional extras

Skip these unless you want them. They need worker version `2026-12-22 check-1` or later.

POST to `https://YOUR-WORKER.workers.dev/active`, header `x-log-token: YOUR LOG_TOKEN`, JSON body:

| Field | What it is | Needed? |
|---|---|---|
| `active` | Today's Active Energy so far | yes |
| `date` | Today, as `yyyy-MM-dd` | yes |
| `yesterday_active` | Yesterday's whole Active Energy | optional |
| `yesterday_resting` | Yesterday's whole Resting Energy | optional |
| `weight_lb` or `weight_kg` | Your latest weigh-in | optional |
| `weight_date` | The day of that weigh-in, as `yyyy-MM-dd` | with a weight |

Yesterday matters because the last time you ran it yesterday was probably hours before midnight.
Resting energy replaces the height-and-weight formula once three days have arrived.

To add them, above **Get Contents of URL**, add:

1. **Find Health Samples** where Type is *Active Energy* and Start Date is *yesterday*, Group By *Day*.
   Then **Calculate Statistics** -> *Sum*. That's `yesterday_active`.
2. The same again with Type *Resting Energy*. That's `yesterday_resting`.
3. **Find Health Samples** where Type is *Weight*, sorted by Start Date, *Latest First*, Limit 1.
   Its **Value** is the weight. Its **Start Date**, through **Format Date** (custom, `yyyy-MM-dd`), is `weight_date`.
4. Add each as a field in the JSON body of **Get Contents of URL**.

Wording differs a little between iOS versions.

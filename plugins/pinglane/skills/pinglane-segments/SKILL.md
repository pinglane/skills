---
name: pinglane-segments
description: Build and edit PingLane segments - groups of subscribers matched by clicks, views, sends, purchases, a purchased product, subscribe date, country, state, city, device type or browser. Use when the store owner wants to target a campaign or reminder at some subscribers, asks who their engaged or inactive shoppers are, or wants a segment created, changed, turned off or deleted.
---

# PingLane segments

A segment is a saved group of subscribers that matches rules. Campaigns and reminders
can target one segment instead of everyone. Sending 300 shoppers a message they care
about beats sending 20,000 a message they ignore, and keeps people from blocking the store.

## How rules combine

A segment has **groups**, and each group has **conditions**:

- Conditions **inside a group** join with **OR**: any one is enough.
- **Groups** join with **AND**: the shopper must match every group.
- Up to 16 groups, and up to 24 conditions per group. Give each group its own `id`.

Example: Group 1 = "Country is India" OR "Country is Nepal". Group 2 = "Clicked at least
once, less than 30 days ago". Result: recently active shoppers in India or Nepal.

Send the rules as one object: `operator` is `AND`, and `groups` is the list of groups. For
this example, the two groups are:

- Group 1: `{ "id": "g1", "operator": "OR", "conditions": [{ "category": "property", "type": "country", "operator": "is", "values": ["India", "Nepal"] }] }`
- Group 2: `{ "id": "g2", "operator": "OR", "conditions": [{ "category": "action", "type": "clicked", "frequency": { "operator": "at_least_once" }, "time": { "operator": "less_than", "amount": 30, "unit": "days" } }] }`

## Conditions

### What the shopper did (`category: "action"`)

| Type | Meaning |
| --- | --- |
| `clicked`, `viewed`, `sent` | Notifications the shopper clicked, saw, or was sent |
| `purchased` | Orders the shopper placed |
| `purchased_product` | Has (or has not) bought one product |

Every action condition needs **both** filters below. To leave one open, send
`"frequency": { "operator": "at_least_once" }` or `"time": { "operator": "anytime" }`.

- **`frequency`** checks the **all-time total**: `at_least_once`, or `more_than`,
  `less_than`, `exactly` with a `count`.
- **`time`** checks the date of the **most recent** one: `anytime`, `before`/`after`
  with a `date`, `between` with `start_date` and `end_date`, or `less_than`/`more_than`
  with an `amount` and a `unit` (`minutes`, `hours`, `days`, `weeks`, `months`).

"Clicked more than 3 times, less than 30 days ago" means more than 3 clicks in total
**and** a last click within 30 days. It does not count clicks inside the 30 days.

`purchased_product` also needs `product_id` and `product_title` (the `id` and `title`
from `search_products` with `include_unavailable: true`, since a past purchase may be of
a product no longer on sale) and `purchase_operator`: `has` or `has_not`. It can't filter
by count or date: always send `frequency` `at_least_once` and `time` `anytime` with it.

### Who and where the shopper is (`category: "property"`)

| Type | Values |
| --- | --- |
| `subscribed` | No values; takes a `time` filter (when they subscribed) |
| `country`, `region`, `city` | Location names, with `operator` `is` or `is_not`. Up to 32 values in one condition |
| `device_type`, `browser` | Device and browser names, with `operator` `is` or `is_not` |

`is_not` leaves out subscribers with no known value: `country` `is_not` `India` does not
include shoppers whose country is unknown.

## Use real values, never guesses

A value must match subscriber data **exactly**. A value no subscriber has makes the rule
match nobody. The reply has a `warning` naming any country, region or city no subscriber
has (and the right spelling when only the case differs), and any device or browser name
PingLane does not record. Nothing warns about a wrong product. If the reply has a
`warning`, fix the rule or tell the owner. Look values up first:

| Rule | Where the values come from |
| --- | --- |
| `country` | `get_subscribers_by_location` with `level: "COUNTRY"`: full English names such as `India`, not codes such as `IN` |
| `region` | `get_subscribers_by_location` with `level: "STATE"`: such as `Maharashtra` |
| `city` | `get_subscribers_by_location` with `level: "CITY"`: such as `Mumbai` |
| `device_type` | `get_subscriber_distribution` with `by: "DEVICE"`: `DESKTOP` or `MOBILE` |
| `browser` | `get_subscriber_distribution` with `by: "BROWSER"`: such as `CHROME`, `SAFARI` |
| `purchased_product` | `search_products` |

Both lookup tools also return subscriber counts, so you can tell the owner how big each
group is before you build the segment. For subscribers with no known location, use the
value `unknown`.

Location is estimated from the shopper's network and can be approximate (VPNs).

## Recipes

| Goal | Rules |
| --- | --- |
| Engaged shoppers | `clicked` at least once, less than 30 days ago |
| Never clicked | `clicked` with `frequency` `less_than`, `count: 1` and `time` `anytime`. Shoppers with no activity yet (never sent anything, no order) are not included |
| Lapsed buyers | `purchased` at least once, `time` more than 60 days ago |
| Bought product X, not product Y | Group 1: `purchased_product` has X. Group 2: `purchased_product` has_not Y |
| New subscribers | `subscribed` less than 7 days ago |
| Mobile shoppers in one country | Group 1: `device_type` is `MOBILE`. Group 2: `country` is the country |

## Steps

1. Ask what the owner wants to achieve, and who should get the message.
2. Look up the real values (table above) and share the counts.
3. Propose the segment in plain words, then build the rules.
4. `create_segment` with a `name` (letters, numbers, spaces, `-` and `_` only, up to 72
   characters) and an optional `description`.
5. The segment shows **Processing** for a few seconds while PingLane counts members,
   then **Active**. It can be targeted right away, but wait until it is **Active** before
   editing it again.

Write dates in time filters with their UTC offset, such as `2026-12-20T10:00:00+05:30`. Use
the store time zone (`default_timezone` from `get_store`) unless the owner names another. A
date alone, such as `2026-12-31`, is a day in the store time zone: `before` and `end_date`
include all of it, `after` and `start_date` count from its first minute.

## Managing segments

- `list_segments` and `get_segment` show Est. Subscribers, Last Synced and the results of
  campaigns sent to the segment. The count can lag a little behind live opt-ins.
- A campaign or reminder checks the segment **when it sends**, so everyone matching at
  that moment gets it.
- `update_segment` changes the name, description or rules. Send only what changes. Rules
  you send **replace all the old rules**, so get the full rules with `get_segment`,
  change them, and send them all back. Campaigns already sent are not affected. Only an
  **Active** segment can be edited: turn an inactive one on first, and wait while one is
  Processing.
- `set_segment_status` to `INACTIVE` hides a segment from targeting; `ACTIVE` turns it
  back on. Nothing is deleted. Asking for the status it already has returns an error, so
  check it with `get_segment` first.
- `delete_segment` removes it for good. The first call returns a summary naming the
  segment, how many campaigns and reminders still use it, and the first few of them;
  show it to the owner and call again with `confirm: true` after they say yes.
- **Before you turn off or delete a segment,** call `get_segment_usage`. It lists the
  draft, scheduled and sending campaigns and the active, paused and draft reminders that
  use the segment; `campaign_total` and `reminder_total` are the full counts, and the
  lists can be shorter. A scheduled or sending campaign that comes due (or is still
  sending) while its segment is inactive is **cancelled**, not delayed; one that is
  mid-send stops part-way. Deleting the segment cancels its scheduled campaigns right
  away, and a sending campaign stops part-way. While the segment is turned off, an
  active reminder **skips** each send that comes due: it stays **Active**, or becomes
  **Completed** if that skipped send was its last; otherwise it sends again at its next
  run once the segment is on again or the reminder uses another segment, but skipped
  sends are not sent later. Deleting the segment also **cancels** its active and paused
  reminders right away, because a deleted segment cannot come back; a cancelled reminder
  cannot be turned back on. A draft cannot send while its segment is off or deleted. Turning the
  segment back on before anything is due avoids all of this; turning it on later does
  not bring back a cancelled campaign. Warn the owner, and move draft and scheduled
  campaigns and draft and active reminders to another segment first, or let a sending
  campaign finish.
- `set_segment_status` to `INACTIVE` has no confirm step: its warning comes back after
  the segment is already off. Check usage and get the owner's yes before calling it.
- A campaign whose segment was deleted or turned off cannot be resent, and sent
  campaigns are not listed by `get_segment_usage`. See the campaigns skill before resending.

## Learn more

The PingLane help center has more on this page: **Segments**.

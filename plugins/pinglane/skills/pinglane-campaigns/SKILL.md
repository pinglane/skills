---
name: pinglane-campaigns
description: Plan, create, schedule, send, resend, cancel and review PingLane campaigns - one-time web push notifications to all subscribers or one segment. Use when the store owner wants to announce a sale, launch or news, send a push notification now or at a set time, check scheduled or sent campaigns, or decide between a campaign, a reminder and an automation. Not for writing to one customer - use pinglane-one-to-one-push.
---

# PingLane campaigns

A campaign is a **one-time send**: one notification to every active subscriber, or to
one segment, either now or at a scheduled time. Write the content with the
`pinglane-notification-copy` skill.

## Campaign, 1-to-1 Push, reminder or automation?

| The owner wants to… | Use |
| --- | --- |
| Announce a sale, launch or store news once | **Campaign** (this skill) |
| Write to one customer, such as "Your size is back" | **1-to-1 Push** (`pinglane-one-to-one-push`) |
| Send the same message on a calendar: every Friday, the 1st of each month | **Reminder** (`pinglane-reminders`) |
| Message shoppers after they subscribe, view a product, leave a cart, or ask for a price drop or restock | **Automation** (`pinglane-automations`) |
| Notify every customer automatically about their order, shipment or refund | Shopify Flow, set up in Shopify (`get_shopify_flow` shows its results) |

PingLane sends web push only. Asked for an email or a text message? Say so, offer a web push, and wait
for a yes.

## Create a campaign step by step

1. **Know the store.** Call `get_store` for the store name, URL, time zone and currency.
2. **Pick the audience.** All subscribers, or one segment from `list_segments`. Small,
   relevant segments beat blasts to everyone. To build one, use `pinglane-segments`.
3. **Write the content** with `pinglane-notification-copy`: `title`, `message`,
   `landing_url`, and optional `icon`, `image`, `action_buttons` and `discount_code`.
4. **Check the plan has room.** For a large send, `get_plan_usage` shows notifications
   left this period. A campaign that runs out mid-send stops and shows **Cancelled**.
   If the limit is too low, the owner can move to a bigger plan on the
   **Pricing & Billing** page in the PingLane app. No tool can change the plan.
5. **Before you schedule or send, show the owner the full notification** (title,
   message, link, audience, time with its time zone) and wait for a clear yes.
   A draft needs no yes.
6. **Save it:**
   - `status: "DRAFT"` saves without sending and needs no yes. If the monthly limit is
     already reached, even a draft is refused: send the owner to **Pricing & Billing**.
   - `status: "SCHEDULED"` with `scheduled_at` sends at that time.
   - `status: "SENDING"` sends now.

### Calls that need `confirm: true`

These return a summary on the first call and act only when called again with
`confirm: true`. Show the summary to the owner and call again after they say yes:

- `create_web_push_campaign` or `update_web_push_campaign` with `SENDING`
- `SCHEDULED` with a `scheduled_at` that passed less than 5 minutes ago (it sends right
  away)
- `resend_campaign`
- `delete_campaign`

A `scheduled_at` more than 5 minutes in the past is refused: ask the owner for a new time.
A `scheduled_at` less than a minute ahead sends right away.

A notification that has reached a shopper's device can't be taken back. `cancel_campaign`
only stops the part of a **Sending** campaign that has not gone out yet. When in doubt,
save a draft and let the owner review it in the dashboard.

## Timing

- Send every time with its **UTC offset**, for example `2026-12-20T10:00:00+05:30`. Tools
  show times the same way, in the store time zone (from `get_store`).
- **Whose time zone?** If the owner names one ("6 PM India time"), use its offset. If they
  name none, use the store time zone. If it is unclear, ask. Use the offset of that date:
  New York is `-05:00` in winter and `-04:00` in summer.
- Name the time zone when you confirm. If the owner uses another zone than the store, say
  both: "6:00 PM India time, 7:30 AM store time".
- In the date filters of `list_campaigns`, a date alone such as `2026-12-31` counts as the
  whole day. A send always needs a time of day.
- Sending starts within 1 to 3 minutes of the chosen time, sometimes up to 5.
- **Sale starting at 10:00:** schedule for 10:00 or 10:05, never earlier, or shoppers
  land on full prices.
- **Sale ending at midnight:** send the last call by 21:00 or 22:00, so slow devices
  still have time.
- Write real clock times in the copy ("ends at 18:00"). Offline devices may show the
  notification later.

## Statuses

| Status | Meaning | What the tools can do |
| --- | --- | --- |
| **Draft** | Saved, not scheduled | `update_web_push_campaign`, schedule or send, `delete_campaign` |
| **Scheduled** | Waiting for its time | `update_web_push_campaign`, `delete_campaign` |
| **Sending** | Handing notifications to push services | `cancel_campaign` stops the rest |
| **Sent** | Finished | Read results; `resend_campaign` sends it again |
| **Cancelled** | Stopped early: by the owner, the monthly limit, a segment that was turned off or deleted, or the app being removed from the store. `list_campaigns` and `get_campaign` give the reason in `cancelled_reason` | `delete_campaign`, or create a new one |

`resend_campaign` creates a new campaign with the same content and sends it now to
everyone who matches its audience at that moment. If its segment was turned off or deleted,
the resend is **refused** and nothing is sent: ask the owner who should get it, then turn the
segment back on (`set_segment_status`; a deleted one cannot come back) or create a new
campaign with the same content. Never pick every subscriber for them. Ask first: it reaches
real shoppers again and counts toward the plan.

## Limits that matter

- New campaigns per day (UTC): **10** on Free, **60** on paid plans. Drafts and resends
  count. Deleting one frees its slot, but no more than 15 (Free) or 100 (paid) can be
  created in one day, deleted ones included.
- A segment is checked **when the campaign sends**, so shoppers who match at that moment
  receive it. People who match later do not get past campaigns.
- One person subscribed on two devices gets the notification on both, and both count.

## Reviewing results

`list_campaigns` and `get_campaign` show Sent, Views, Clicks, View Rate, CTR, Orders and
Attributed Revenue. Results keep growing for days: views arrive as devices come online,
and orders count for 7 days after a click. Judge a campaign after a week. See
`pinglane-reports` for what each number means.

## Learn more

The PingLane help center has more on these pages: **Create a campaign**, **Delivery
timing** and **Limits**.

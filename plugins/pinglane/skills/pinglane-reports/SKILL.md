---
name: pinglane-reports
description: Read and explain PingLane results - Sent, Views, Clicks, View Rate, CTR, Orders and Attributed Revenue - for campaigns, reminders, automations and the whole store, plus subscriber count, growth, location, device and browser breakdowns, plan usage, the store's current plan and its team members. Use when the store owner asks how notifications are performing, how many subscribers they have, which plan they are on or when it renews, who has access to PingLane, why views are lower than sent, why numbers differ from Shopify, or which message worked best.
---

# PingLane reports

## What each number means

| Metric | Counts | Keep in mind |
| --- | --- | --- |
| **Sent** | Notifications accepted by browser push services | Sent is not seen: devices can be offline or muted |
| **Views** | Notifications shown on a screen | Arrive over days as devices come online |
| **Clicks** | Clicks on the notification or a button | Closing it (×) is not a click |
| **View Rate** | Views ÷ Sent | Below 100% is normal |
| **CTR** | Clicks ÷ **Views** | Not Clicks ÷ Sent |
| **Orders** | Orders within 7 days of a click, in the same browser | Last click wins across all PingLane messages |
| **Attributed Revenue** | Checkout total of those orders | Includes shipping and tax; refunds are not subtracted |

In tool results, `view_rate` and `ctr` are already percentages. Money is in the store's
default currency (`get_store`); PingLane does not convert currencies.

## Where the numbers come from

| Question | Tool |
| --- | --- |
| How is web push doing overall (campaigns, reminders, automations and Shopify Flow together), in total or per day/week/month/quarter? | `get_campaign_report` (`group_by` needs `start_date` and `end_date`) |
| How did one campaign do? | `get_campaign` or `list_campaigns` |
| How did one reminder or automation do? | `list_reminders`, `list_automations`. `get_reminder` and `get_automation` show settings and messages, not results |
| How did a 1-to-1 Push do? | No tool. The owner sees it in the dashboard under **Web Push → 1-to-1 Push** |
| How did segment targeting do? | `get_segment` shows results of campaigns sent to it |
| How did Shopify Flow messages do? | `get_shopify_flow` |
| How many subscribers now? | `get_subscriber_count` |
| How many new subscribers per period? | `get_subscriber_growth` |
| Where are subscribers? | `get_subscribers_by_location` (country, state, city) |
| Which devices and browsers? | `get_subscriber_distribution` |
| How much of the plan is used this period? | `get_plan_usage` |
| Which plan is the store on? When does it renew or end? | `get_my_subscription` (plan, status, price, member since, current period, renews or ends on) |
| What plans and prices are there? | `list_plans` (Free, Indie and Pro) |
| Who can open the store in PingLane? | `list_team` (name, role, last sign-in) |

The plan tools only read. To upgrade, downgrade, cancel or renew the plan, the owner
opens **Pricing & Billing** in the PingLane app. Send them
there too when a tool says the monthly limit is reached. Only the store owner can cancel
or go down to Free, not staff or a collaborator.

In `get_plan_usage`, `bonus` is extra notifications each period that PingLane gave the
account. It is already included in `limit`, so do not add it again. Mention it only when
it is more than 0.

`list_team` only reads, and shows no email addresses. Somebody who has access in Shopify but
never opened PingLane is not in the list. To add a person, the owner gives them access to
PingLane in the Shopify admin. To remove one, the store owner takes that access away in
Shopify first, then removes the person under **Account menu → Team members**. Only in
PingLane is not enough: whoever still has access in Shopify can sign in again.

All subscriber tools return **counts only**. No tool returns a shopper's personal details.

## Dates

`get_campaign_report` and `get_subscriber_growth` group days in **UTC**, like the
dashboard reports. Say "UTC days" when you show them; Shopify uses the store's local
time zone, so late-night orders can land on different days. Other tools show times in the
store time zone.

## Explaining results honestly

- **Views lower than Sent** is normal: devices offline past the expiration time,
  notifications muted for the whole browser in system settings, or a connection that
  dropped before the view was reported.
- **Numbers keep changing for a week.** Views and clicks arrive late, and orders count
  for 7 days after each click. Wait a week before judging a campaign.
- **Attributed Revenue is a comparison signal, not proof** that push alone made the sale.
  An order within 7 days of a push click counts even if an email closed it. Never add it
  to email or ad revenue as separate sales.
- **Why PingLane differs from Shopify:** cross-device purchases (clicked on a phone,
  bought on a laptop) are not attributed, orders after 7 days are not counted, refunds
  are not subtracted, and days are UTC.
- One person on two devices is two subscribers.

## Good comparisons

- Two campaign titles against each other (CTR).
- Cart Recovery against Browse Reminder. Results per step are only in the dashboard.
- A segmented send against a send to everyone.
- This month's subscriber growth against last month's.

When results are weak, suggest one change at a time: a clearer first 40 characters, a
landing page that matches the title, a smaller and more relevant segment, or a better
send time. See `pinglane-notification-copy`.

## Learn more

The PingLane help center has more on these pages: **Reports**, **Attributed revenue**
and **How subscribers are counted**.

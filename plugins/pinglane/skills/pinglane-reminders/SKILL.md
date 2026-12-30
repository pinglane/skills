---
name: pinglane-reminders
description: Create and manage PingLane reminders - web push notifications that send once at a future time or repeat daily, weekly, monthly or yearly in the store time zone. Use when the store owner wants a recurring or calendar-based notification (weekly drops, monthly promotions, yearly events), a one-time notification planned ahead, or wants to change, stop or review a reminder.
---

# PingLane reminders

A reminder sends a notification on a calendar: **once** at a future date, or
**repeating** daily, weekly, monthly or yearly. Each reminder keeps one message and one
running total of results.

Use a **campaign** (`pinglane-campaigns`) for a single announcement, and an
**automation** (`pinglane-automations`) for messages triggered by what a shopper does.
Write the content with `pinglane-notification-copy`.

## Schedule options

The schedule goes in the tool's `schedule` field, in one of two shapes:

- Once: `{ "type": "ONE_TIME", "schedule": { "send_at": "2026-12-20T10:00:00+05:30" } }`
- Repeating: `{ "type": "RECURRING", "recurrence": { "frequency": "WEEKLY", "interval": 1, "days_of_week": [5], "start_at": "2026-12-18T09:00:00+05:30", "end_mode": "NEVER" } }`

| Setting | Choices |
| --- | --- |
| **Type** | `ONE_TIME` with `send_at` inside `schedule`, or `RECURRING` with `recurrence` |
| **First send** | In the future when you set it, up to 1 year ahead |
| **Frequency** | `DAILY`, `WEEKLY` (one or more `days_of_week`, 0 = Sunday to 6 = Saturday), `MONTHLY` (a `day_of_month` from 1 to 31, or `nth_weekday`, such as `{ "ordinal": 2, "weekday": "tuesday" }` for the 2nd Tuesday), `YEARLY` |
| **Interval** | Every 1 to 365 days, weeks, months or years: `interval: 2` with `WEEKLY` is every two weeks |
| **Stops** | `end_mode`: `NEVER`, `AFTER_OCCURRENCES` (with `max_occurrences`) or `ON_DATE` (with `end_at`, later than `start_at`) |

- Send every time with its **UTC offset**, as in the examples. If the owner names a time
  zone, use its offset on that date. If they name none, use the store time zone. If it is
  unclear, ask.
- `end_at` can be a date alone, such as `2027-01-31`: that whole day still counts.
- A repeating reminder sends at `start_at`'s time of day, in the **store time zone**
  (from `get_store`), and keeps that local time through daylight saving changes.
  Shoppers elsewhere get it at the same moment in their own time.
- `days_of_week` and `day_of_month` are days in the store time zone too. If the owner uses
  another zone, work out the store's day first: Monday 02:00 in India is still Sunday in
  New York. Tell the owner the store time it repeats at, because their own time can move
  by an hour when clocks change.
- Day 29, 30 or 31 sends on the last day in shorter months. A "5th Friday" sends on the
  last Friday in months with only four.
- Sending starts within 1 to 3 minutes of the scheduled time, sometimes up to 5.

The first send happens exactly at `start_at`, so pick a `start_at` that falls on one of
the chosen days.

For a store in India, the repeating example above means every Friday at 09:00, starting on Friday 18 December
2026 and never stopping.

## Create a reminder

1. Agree the schedule with the owner in plain words: "Every Friday at 09:00 India time,
   no end date."
2. Pick the audience: all subscribers, or a segment from `list_segments`.
3. Write the message. It repeats, so avoid one-time words such as "this weekend only" or
   "ends tonight" unless the schedule matches them.
4. `create_web_push_reminder` with a `name` (up to 128 characters, only the owner sees it), an
   optional `description`, the `schedule` and the message.
   - `status: "DRAFT"` saves it without sending.
   - `status: "ACTIVE"` schedules real sends to shoppers. Before you use it, show the
     owner the message, schedule and audience in plain words and wait for a clear yes.

## Statuses

| Status | Meaning |
| --- | --- |
| **Draft** | Saved, nothing sends |
| **Active** | Live; shows the next run and last send. While its segment is turned off, each send is skipped, and a skipped last send leaves it **Completed**, see below |
| **Paused** | The app was removed from the store; resumes if it is added back within 25 days |
| **Completed** | All sends done: a one-time reminder sent, or the stop rule was reached |
| **Cancelled** | Stopped for good, with `deactivate_reminder` or because its segment was deleted (`cancelled_reason`: `SEGMENT_DELETED`) |

## Changing and stopping

- `update_web_push_reminder` edits a draft or active reminder. Only the fields you send change,
  and changes apply from the **next** send. `schedule` is replaced as a whole: get it
  with `get_reminder` and send the full object.
- A running repeating reminder keeps its `start_at`, although it has passed. A new
  `start_at` must be in the future. A draft whose first send has passed needs a new
  future `start_at` (or `send_at`) with any edit.
- The sends so far count toward `max_occurrences`. A number that is already reached, or
  an `end_at` before the next send, is refused. While a send is due or running, the edit
  is refused too: try again a few minutes later.
- An active reminder can't go back to draft. Cancelled and completed reminders can't be
  edited; create a new one instead. Setting `segment_id` to null sends to every
  subscriber, and the reply warns about it: tell the owner.
- `deactivate_reminder` stops an active reminder for good. It can't be turned back on;
  create a new one instead. Ask first. A draft never sends, so delete it instead.
- `delete_reminder` deletes a **draft** only. The first call returns a summary naming the
  reminder; show it to the owner and call again with `confirm: true` after they say yes.

## Good to know

- A segment is checked at each send, so new matching shoppers are included.
- If the monthly limit is reached when a send is due, that one is skipped, not sent late.
  A skipped send still counts toward `max_occurrences`.
- If the target segment is turned off when a send is due, that send is skipped, like a
  send at the monthly limit: it is not sent later, and it still counts toward
  `max_occurrences`. The reminder stays `ACTIVE` (or `COMPLETED` if that was its last
  run), and `next_run_at`, `last_sent_at` and `executions` keep moving although nothing
  was sent. It sends again at its next run once the segment is turned back on, or after
  you move it to another segment with `update_web_push_reminder`. To check whether an `ACTIVE`
  reminder is skipping its sends, read its segment with `get_segment`: `INACTIVE` means
  every send is skipped until the segment is on again. A flat Sent alone is not proof: a
  send skipped at the monthly limit, or a segment that matched nobody, also leaves Sent
  unchanged. Never deactivate a reminder on that hint alone.
- Deleting the target segment cancels every active or paused reminder that uses it right
  away, because a deleted segment cannot come back. `get_reminder` then shows
  `CANCELLED` with `cancelled_reason` `SEGMENT_DELETED`, and the dashboard says "Its
  segment was deleted". It cannot be turned back on: to keep sending, create a new
  reminder with another segment. Check with `get_segment_usage` before turning off or
  deleting a segment.
- Results (Sent, Views, Clicks, View Rate, CTR, Orders, Attributed Revenue) add up across
  every send of the reminder. Read them with `list_reminders`; `get_reminder` has no
  results.

## Learn more

The PingLane help center has more on these pages: **Reminders** and **Delivery timing**.

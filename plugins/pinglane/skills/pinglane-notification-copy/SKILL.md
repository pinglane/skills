---
name: pinglane-notification-copy
description: Write PingLane web push notifications that shoppers read and click - title, message, landing URL, icon, image, action buttons, discount code, personalization variables, expiration and require interaction. Use when drafting or editing the content of a PingLane campaign, 1-to-1 Push, reminder or automation message, or when the store owner asks for notification ideas, copy, emoji, or why a notification looks cut off.
---

# Writing PingLane notifications

A web push notification lands on a shopper's lock screen or screen corner, next to
messages from every other site and app. Shoppers glance at it for about a second. Every
field below exists to make that second count.

Use this skill for the content of any PingLane message: campaigns
(`create_web_push_campaign`, `update_web_push_campaign`), 1-to-1 Pushes (`send_web_push_to_customer`), reminders
(`create_web_push_reminder`, `update_web_push_reminder`)
and automation steps (`update_automation_message`).

## Voice

Write like PingLane: a helpful shop neighbour who knows the product well.

- **Plain:** short sentences and common words. Many shoppers read English as a second language.
- **Concrete:** the real offer, the real product, the real time. "30% off linen shirts, today only", not "Big news inside!".
- **Honest:** no fake urgency, no countdowns that are not real, no claims the store cannot back up.
- **Calm:** no ALL CAPS, no stacked exclamation marks, at most one emoji.
- **For the shopper:** say what they get, not what the store wants.

## The fields

| Field | Rule | Aim for |
| --- | --- | --- |
| **Title** | Required, up to 176 characters | Under 40 characters. Put the key detail first. |
| **Message** | Required, up to 280 characters | Under 100 characters. One idea. |
| **Landing URL** | Required, must start with `https`, up to 512 characters, at most one variable | The exact page the title promises: the product or collection, not the home page. |
| **Icon** | Optional, square (1:1). In the tools, an `https` image link | The store logo, 256 × 256 px or larger, on a solid background. Safari shows the site icon instead. |
| **Image** | Optional, any ratio, shown as a 2:1 banner. In the tools, an `https` image link | 1440 × 720 px. Only Chrome-family browsers on Windows and Android show it. |
| **Action buttons** | Optional, up to 2 in `action_buttons`, each `{ "title", "url" }`: title up to 64 characters, `https` URL | Labels of 12 to 15 characters: "Shop Now", "View Cart", "Claim 20%". |
| **Discount code** | Optional, an active Shopify discount code | Say the offer in the text too: "15% off, applied at checkout". |
| **Expiration** | 5 minutes to 7 days | As long as the message stays true. See below. |
| **Require interaction** | On or off. The tools set it on campaigns and 1-to-1 Pushes only (`require_interaction`, on by default); reminders and automation messages keep it on | On for carts, restocks, price drops and big sales; off for gentle news. |

Phones and computers cut text with `…` around 35 to 45 title characters and 45 to 140
message characters, depending on the device. PingLane never shortens text; the device
does. That is why the first words matter most.

### Good and weak titles

| Weak | Better |
| --- | --- |
| Hello! We have some exciting news to share with you today | 30% off linen shirts, today only |
| Click here to see what is new this week | New drop: Oslo Boots in 3 colors |
| HURRY!!! SALE ENDING SOON 🔥🔥🔥 | Sale ends tonight at 22:00 |

## Images and where they show

- The large image shows only in Chrome, Edge, Brave, Opera and Samsung Internet on
  **Windows and Android**. Mac, iPhone, iPad, Safari and Firefox never show it, so the
  title and message must carry the whole offer.
- Keep the product and any text in the middle of the image. Android can trim the top
  and bottom.
- To reuse an image the owner already uploaded, call `list_images` and use its `url`.
  For a product photo, `search_products` returns product images and each product's
  storefront `url` for the landing URL. It lists only products shoppers can open; never
  link one whose `url` is null. Any public `https`
  image link works too. PingLane does not check the link, so make sure it opens an image.
  Images can't be uploaded through these tools; the owner uploads new ones in the
  dashboard (PNG, JPEG, WebP, GIF or AVIF, up to 3 MB).

## Action buttons

- Safari ignores buttons, and Mac and Android hide them until the shopper opens the
  notification. The landing URL must work on its own.
- A discount applies only to the main notification click, not to buttons.
- Clicks on buttons count as Clicks.

## Discount codes

- Find codes with `list_discounts` (search, or check one exact code). A code that does
  not exist in Shopify, or has expired, is refused and nothing is saved. A code set to
  start later is accepted, so check its start date against the send time.
- Keep the landing URL on the store's own domain. The tools accept another domain, but
  the discount is then left off the link without a warning.
- Shopify still checks the code's rules at checkout: minimum spend, products, dates,
  usage limits.
- Set the notification's expiration to end before the discount does.
- In multi-step automations, keep step 1 without a discount and add a small one in a
  later step, so shoppers who would buy anyway pay full price.

## Personalization variables

Variables are filled for each shopper at send time.

| Variable | Works in |
| --- | --- |
| `{{ first_name }}`, `{{ last_name }}`, `{{ customer_name }}` | Everywhere |
| `{{ store_name }}`, `{{ store_url }}` | Everywhere |
| `{{ product_name }}`, `{{ price }}`, `{{ currency }}`, `{{ product_url }}`, `{{ collection_url_all }}` | Browse Reminder, Cart Recovery, Price Drop Alert, Back in Stock |
| `{{ cart_url }}` | Browse Reminder, Cart Recovery |
| `{{ checkout_url }}` | Cart Recovery |

- Campaigns, 1-to-1 Pushes, reminders and Welcome Notifications have **no product or cart
  variables**:
  they are not tied to one product view.
- Most shoppers are not signed in when they subscribe, so names are often missing.
  Always give names a fallback: `{{ first_name | default: 'there' }}`, and read the
  sentence with the fallback in place.
- `{{ price }}` is a plain number. Pair it with `{{ currency }}`: `Now {{ price }} {{ currency }}`.
- Put `{{ product_name }}` early. Product names can be long.
- A misspelled variable becomes empty text. Copy names exactly from this table. For an
  unknown variable in a link, the reply has a `warning`: fix it or tell the owner.

## Expiration and tracking tags

Expiration is how long browser push services hold a notification for a device that is
offline. After that, it is dropped, so nobody gets a stale offer days later.

The tools set expiration and UTM tracking tags for automation messages only:

- **A campaign or reminder created with the tools** is sent with a 3-day expiration and
  no UTM tags. If the owner wants UTM tags, add them to the landing URL yourself, or the
  owner sets them in the dashboard editor. They can change the expiration there too.
- **Editing a message** keeps the expiration and UTM tags it already has.
- **An automation message** follows the store settings until it gets its own values:
  `update_automation_message` sets `expiration_seconds` and `utm_params`, and `null` goes
  back to the store settings.
- **1-to-1 Pushes and Shopify Flow messages** always use the store settings from
  **Settings → Web Push**. `get_web_push_settings` shows the store's UTM tags and
  `update_web_push_settings` changes them. Only the owner can change the store's default
  expiration, in the dashboard.

When a message needs a different expiration, suggest a value from this table. Set it
yourself on an automation message; for the others, tell the owner where to change it.

| Message | Expiration |
| --- | --- |
| Flash sale ending in hours | 1 to 4 hours |
| Weekend promotion | 24 to 48 hours |
| New collection or launch | 3 to 7 days |
| Back in stock or price drop | 1 to 2 days |
| Weekly reminder | Shorter than the gap between sends |

## Before you save

1. The title works alone, front-loaded, under 40 characters.
2. The message adds one useful detail.
3. The landing URL opens the page the title promises.
4. The offer is in the text, not only in the image.
5. Variables are allowed for this message type and have fallbacks.
6. Time words are real clock times ("ends at 18:00"), not "ends in 1 hour".

Before a campaign is scheduled or sent, a 1-to-1 Push is sent, or a reminder is made
active, show the owner the
title, message, link and send time, and wait for a clear yes. An automation message edit
saves straight away: read the new text back to the owner.

## Learn more

The PingLane help center has more on these pages: **Notification fields**, **Title and
message**, **Personalization**, **Discount codes** and **Browser support**.

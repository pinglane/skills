---
name: pinglane-opt-in-prompts
description: Explain, create and change how shoppers subscribe to PingLane web push - opt-in prompts (prompt styles, words, theme color, display rules), the browser's native prompt, the blocked shoppers guide (resubscribe prompt), the subscribe button, iPhone and iPad Home Screen rules, and growing subscribers. Use when the store owner asks how to get more subscribers, wants a new prompt or different words, colors, timing or pages, asks why a prompt is not showing, which style to use, what happens when a shopper blocks notifications, or how shoppers turn notifications off.
---

# How shoppers subscribe

Shoppers subscribe in two taps, with no email or phone number. Everything else in
PingLane depends on this step: no subscribers, nobody to notify.

`check_store_setup` tells you whether the PingLane app embed is on in the Shopify theme;
without it, no prompt or button can appear. It also says whether the store is
password-protected (then nothing shows), and gives an `activation_url` the owner can open
to switch the embed on.

## Changing prompts with the tools

| Tool | What it does |
| --- | --- |
| `list_prompts` | The store's prompts: name, status, whether it is the browser native prompt, and a preview |
| `get_prompt` | One prompt's words, theme color, display rules and preview |
| `list_prompt_styles` | The styles a new prompt can start from |
| `create_prompt` | A new prompt from a style, with your words, theme color and rules. Needs a `name` and a `description` (only the owner sees them). Saved as a **draft** unless you send `status: "ACTIVE"`; shoppers see only active prompts |
| `update_prompt` | Changes words, theme color, display rules, name or status, in one call |
| `delete_prompt` | Removes a prompt, after the owner says yes (`confirm: true`) |
| `get_resubscribe_prompt`, `update_resubscribe_prompt` | The blocked shoppers guide: its words, colors, theme color, corner rounding, shadow and page backdrop |

How to work:

- **Just make the change** the owner asked for. Creating and changing prompts needs no
  yes first. Only `delete_prompt` does.
- **Showing how a prompt looks:** `list_prompts`, `get_prompt`, `create_prompt` and
  `update_prompt` return a `preview` with the prompt's `html`, the `stylesheet_url` the
  storefront uses and `how_to_render`. To draw the prompt, load that stylesheet and put the
  HTML on a full-size page; set `data-device` to `desktop` or `mobile` on its first element.
  The page backdrop is not in the HTML: when `page_backdrop` is on, dim the page behind
  the prompt yourself. The browser native prompt has no preview, because the browser
  draws it. A long `list_prompts` reply is cut off at 50 KB: ask for fewer with `limit`,
  or use `get_prompt`.
- **Talk in plain words.** Say "The Allow button now says Turn on alerts" or "It now waits
  10 seconds and skips the cart page". Never show JSON, field names or ids.
- **Words:** `headline`, `message`, `allow_button`, `dismiss_button`. Some styles lack a
  part (Split Action has no headline, Accent Badge has no dismiss button).
  `list_prompt_styles` does not say which. A word the style lacks is refused, and the
  error names the words it has; `get_prompt` shows only the words a prompt has.
- **A new prompt is ready to use.** It starts with the words and display rules of its
  style, and the store's real name where the style shows one. Send only what the owner
  wants different, and tell them the words and timing it starts with. The words speak of
  sales and new arrivals: if the store has no sales, offer other words.
- **`{{store_name}}` in words you send is not filled in,** on the store or in the preview.
  Write the store's name itself (`get_store`). If an older prompt still shows the
  placeholder, replace it and tell the owner.
- **Theme color:** one of Slate, Indigo, Blue, Sky, Teal, Emerald, Lime, Amber, Orange,
  Rose, Pink, Purple, or any hex such as `#2563eb`. It recolors the parts drawn in the
  prompt's main color: the Allow button, the bell icon and the circle behind it. The
  dismiss button and close icon change only if they already use that color; in most
  styles they are gray and stay gray. The card background and text keep their colors.
  In the Safari, Modern Safari, Split Action and Spotlight styles the bell is a
  picture, so the bell and its circle keep their colors. Tell the owner, and point them
  to the prompt editor if they want to change them.
- **Display rules** match the dashboard's **Display rules** sheet: `trigger` (delay or
  scroll), `delay_seconds`, `scroll_percentage`, `total_times_to_show` (`-1` for no
  limit), `wait_days_after_dismiss`, `devices`, `browsers`, `show_on_urls` /
  `hide_on_urls`, `show_in_countries` / `hide_in_countries` (two-letter codes),
  `page_backdrop` and `backdrop_strength`. A hide rule always wins: the same country or
  page on both lists is refused. A show country list already hides every other country,
  so a hide country list next to it does nothing; the tool warns when that happens.
- **Not in the tools:** layout, fonts, images, sizes and the color of a single part.
  Point the owner to the prompt editor under **Permission Prompts** for those.
- **Browser native prompt:** the browser draws it, so its words and colors can't change
  and it has no page backdrop. Only its display rules change. Turning on Firefox or
  Safari for it is refused. `get_prompt` may still list them as on, but the store never
  shows a native prompt in those browsers.
- **Limits:** a store can have 20 active and 60 total prompts on the Free plan, and 80
  and 160 on paid plans. `create_prompt` is refused past that.

## Why there are two steps

Browsers let a site show their **native prompt** (the store's web address
"wants to show notifications") until the shopper answers. If the shopper clicks **Block**, the browser
never lets the store ask again. Only the shopper can undo that, in browser settings.

So PingLane shows its own **opt-in prompt** first, in the store's colors and words.
Shoppers who are not ready click "Not now", which costs nothing. Only shoppers who say yes
("Notify me" in a new prompt) see the native prompt, with its own **Allow** button. This
protects the store from permanent blocks.

## Prompt styles

| Style | Looks like | Best for |
| --- | --- | --- |
| **Toast** | Compact card in the top right corner | Minimal, low interruption; mobile-heavy stores |
| **Corner** | Card in the bottom right corner | Most stores; room for a logo and a reason to subscribe |
| **Safari Classic** / **Modern Safari** | Centered card | A familiar dialog look |
| **Spotlight** | Centered card with a dimmed background | Launches, drops, big sales |
| **Split Action** | Card in the top right corner with two choices | A clear yes or later |
| **Safari** | Wide top banner | Desktop-heavy stores |
| **Accent Badge** | Small top badge with one button | Friendly, unobtrusive |
| **Native** | Shows the browser's own prompt directly | Not recommended (see below) |

Pass `style` to `create_prompt` exactly as `list_prompt_styles` names it (the names in
this table). The docs call Corner "Corner card", Safari "Safari banner" and Native
"Browser native"; those longer names are refused.

The **Native** style (the browser native prompt) skips the safe first step. Safari and Firefox never show a native
prompt without a click, so it only works on Chrome-family browsers, and every dismissal
brings the store closer to a block. If an owner insists, they need two prompts: Native
for Chrome only, and another style for Safari and Firefox only.

## Prompt copy

Say what the shopper gets and how often: "Restock alerts and early sale access. About
one message a week." Avoid "Subscribe to our notifications". Keep it short, honest and
in the store's language.

## Targeting and timing

| Rule | Options | A new prompt starts with |
| --- | --- | --- |
| Trigger | After a delay (0 to 300 seconds) or after scrolling (0 to 100%) | A delay that depends on the style |
| Pages | Up to 32 URLs on the show list and 32 on the hide list (contains / is exactly); hide wins | All pages |
| Devices | Desktop, Mobile | Both |
| Browsers | Chrome (all Chrome-family browsers), Firefox, Safari (all iPhone and iPad browsers) | All; Native: Chrome only |
| Countries | Up to 32 on the show list and 32 on the hide list | All |
| Show count | 1 to 1,000 times, or unlimited | Depends on the style |
| Hide after "Not now" | 0 to 365 days | Depends on the style |

What each style starts with:

| Style | Delay | Show count | Hide after "Not now" |
| --- | --- | --- | --- |
| Toast, Corner, Split Action, Safari, Accent Badge | 10 seconds | 10 times | 7 days |
| Safari Classic, Modern Safari, Spotlight | 20 seconds | 5 times | 14 days |
| Native | 20 seconds | 3 times | 14 days |

Spotlight also dims the page behind it (40%). Prompts the store already has keep their own
rules: read them with `get_prompt`.

Advice to give:

- Keep the style's delay, or use 5 to 20 seconds, never 0. A visitor who just arrived
  has not seen what the store sells.
- Exclude `/cart` and `/checkout` so buyers are never interrupted.
- Multiple active prompts can't be ranked. Keep their rules from overlapping, for
  example an everyday Toast that excludes `/collections/sale` and a Spotlight that
  includes it.

## The blocked shoppers guide (resubscribe prompt)

When a shopper who blocked notifications later says yes on an opt-in prompt, the
subscribe button or the product alert button, PingLane shows illustrated steps for their
exact browser to unblock the store, then a reload button (**Done, Reload** by default).
It never appears uninvited. After they unblock, PingLane turns their earlier subscriber
record back on if it still recognizes the browser; otherwise it creates a new one.
There is one guide per store. Change its words and colors with
`update_resubscribe_prompt`, or under **Permission Prompts → Resubscribe Prompt**.
Colors are hex or `transparent`. Its theme color picks readable button text (dark on
light colors such as Amber). A button or link color you set by hand wins over the theme,
which then reads as customized. It has no preview in the tools: point the owner to the
mock on the **Resubscribe Prompt** page to check the look.

## The subscribe button

A theme block (for example in the footer) that lets shoppers turn notifications **on and
off** whenever they choose. It shows the native prompt directly on click, and it is the
clearest way for shoppers to turn notifications off, because notifications have no
unsubscribe link. It hides itself in browsers that can't get notifications. Owners add it
from **Permission Prompts → Subscribe Button → Add to theme**. To guide the owner through
adding and styling it, use `pinglane-store-buttons`.

For price drop and restock requests on product pages, the **product alert button** does
the same job and saves the request in the same click (see `pinglane-store-buttons`).

## iPhone and iPad

Apple allows web push only for sites added to the **Home Screen** (iOS 16.4 or later).
In a normal Safari or Chrome tab, no prompt can appear. Shoppers tap **Share → Add to
Home Screen**, open the store from the new icon, and then subscribe. On iOS 16.4 to 18
the store also needs a Web App Manifest. Expect most subscribers to come from Android
and desktop.

## Who never sees a prompt

Shoppers already subscribed in that browser, shoppers who turned notifications off,
shoppers who recently dismissed or blocked (until the hide days pass), shoppers who
reached the prompt's show count, visitors excluded by the prompt's rules,
password-protected stores, and iPhone or iPad visitors outside a Home Screen web app. A
store with no **active** prompt shows none: drafts and inactive prompts never show.

Nobody can subscribe in a private or Incognito window. Some browsers show no prompt there.
Chrome and Edge can still show it, but after **Allow** the browser refuses by itself. Ask
the owner to test in a normal window.

## Learn more

The PingLane help center has more on these pages: **Opt-in prompts**, **Targeting and
timing**, **Blocked shoppers**, **Subscribe button**, **iPhone and iPad** and **Prompt
not showing**.

---
name: pinglane-store-buttons
description: Guide a Shopify store owner, step by step, to add and style PingLane's two theme buttons - the Subscribe button (footer, banner, contact page, blog posts) and the Product alert button for Price Drop Alert and Back in Stock (under Add to cart) - in the Shopify theme editor, following PingLane's guidelines. Use when the owner wants a subscribe or "notify me" button on their store, asks where to put it, what text or colors to use, wants to hide the floating bell, or says a button is not showing.
---

# Add PingLane buttons to a Shopify store

PingLane has two buttons that store owners add to their own Shopify theme:

| Button | What it does | Where it goes |
| --- | --- | --- |
| **Subscribe button** | Shoppers turn notifications on, and off again, whenever they choose | Anywhere: footer, banner, contact page, blog posts |
| **Product alert button** | Shoppers ask for a Price Drop Alert or Back in Stock alert on one product | Product pages only, just below **Add to cart** |

No tool can edit the store's theme. The owner adds both buttons in Shopify's theme
editor, by picking them from a list, with no code. Your job is to guide them there one
step at a time, suggest good text and colors, and help them check the result.

## Before you start

1. Run `check_store_setup`. If the PingLane app embed is off, nothing PingLane adds can
   show on the store. Tell the owner: in the theme editor, select the **App embeds**
   icon in the narrow bar on the far left, switch on **Web push**, then select **Save**.
   You can also give them the `activation_url` from `check_store_setup`: it opens the
   theme editor with **Web push** ready to switch on.
2. For the Product alert button, run `list_automations`. The button shows only when the
   automation for the chosen size or color is on: **Price Drop Alert** when it is in
   stock, **Back in Stock** when it is sold out. With only one on, the button is missing
   on the other kind of product. Offer to turn on what the owner wants with
   `set_automation_status`.
3. Ask which button they want, if it is not clear. Many stores want both: the Subscribe
   button in the footer, and the Product alert button on product pages.

If the owner has never used the theme editor, explain its three parts first:

- **Top bar:** a page picker in the middle (it usually says **Home page**) and **Save**
  on the right.
- **Left sidebar:** the page's **sections** from top to bottom (Header, Image banner,
  Footer). A section holds smaller **blocks**, such as a heading or a button.
- **Preview:** the store as shoppers see it. Nothing changes on the live store until
  they select **Save**.

## Add the Subscribe button

Steps for the owner:

1. In PingLane, open **Permission Prompts** and select the **Subscribe Button** tab.
2. Select **Add to theme**. The theme editor opens in a new tab, on the home page.
3. If the preview already shows a **Get notifications** button, Shopify added it. Go to
   step 6.
4. In the left sidebar, find the section that should hold the button, for example
   **Footer**, and select **Add block** under it.
5. Select the **Apps** tab, then **Subscribe button**.
6. Select **Subscribe button** in the left sidebar and set its text and colors on the
   right (see "Good text and colors" below).
7. Select **Save**.
8. Back in PingLane, select **Check again**. The badge changes to **Added to theme**.

Once a button is on the theme, the dashboard button reads **Open theme editor** instead
of **Add to theme** or **Add to product page**. The badge can say **Added to theme**,
**Not added**, **Theme not supported** or **Status unknown** (PingLane could not read
the theme).

**Where to put it.** Suggest the place that fits the owner's goal:

- **Footer:** shows on every page. The best default.
- **Blog posts:** a reader who finished an article is a good moment to ask. Choose
  **Blog posts** in the page picker, then add the button at the end of the article
  section.
- **Contact or FAQ page:** where shoppers look for "how do I stop notifications".
- **A banner on the home page:** for a launch or a sale, with text such as
  `Get sale alerts`.

**The section has no Add block, or no Apps tab.** Some sections, such as many footers,
only accept the blocks the theme made for them. Add it as a section of its own: select
**Add section**, open the **Apps** tab, select **Subscribe button**, then drag the new
section into place.

## Add the Product alert button

Steps for the owner:

1. In PingLane, open **Automations**, then **Price Drop Alert** or **Back in Stock**, and
   select the **Opt-in Widget** tab.
2. Under **Product alert button**, select **Add to product page**. The theme editor opens
   on a product page.
3. If the preview already shows **Alert me on price drop** or **Notify me when
   available**, Shopify added it. Go to step 6.
4. In the left sidebar, find the section with the product's title, price and **Add to
   cart**. It is usually called **Product information**. Select **Add block** inside it.
5. Select the **Apps** tab, then **Product alert button**.
6. Drag **Product alert button** so it sits just below **Buy buttons** (the block with
   **Add to cart**). Then set its text and colors on the right.
7. Select **Save**.
8. Back in PingLane, select **Check again**. The badge changes to **Added to theme**.

One button serves both automations. It shows the price drop text when the chosen size
or color is in stock, and the back in stock text when it is sold out, and switches when
the shopper picks another one. The owner adds it once per product layout. If some
products use another layout (Shopify calls it a template), they pick it in the page
picker and add the button there too.

**The bell.** On a product page with this button, the floating bell never shows, so
shoppers never see two ways to do the same thing. Product pages without the button keep
the bell, which only subscribed shoppers see. Once the button is on every product layout, the owner can hide the bell with
`update_automation_opt_in_widget` and `enabled: false`, once for each automation. Never
hide the bell while the button is missing: shoppers would have no way to ask for an
alert.

## Good text and colors

Both buttons use the theme's own font. Help the owner match the rest of the store:

- **Look at the store first.** Ask for the store's main button color, or the color of
  **Add to cart**. Suggest that for the button.
- **Product alert button:** make it look like the theme's second button. Keep the white
  background, and set **Text** and **Border** to the brand color. Match **Corner
  radius** to **Add to cart**, so the two look like a pair. Keep **Full width** on.
- **Subscribe button:** in a dark footer, use a light background with dark text, or the
  other way round. Make sure the text is easy to read.
- **Write the store's own words,** short and concrete. For example `Get restock and sale
  alerts`, `Notify me about new drops`, or `Tell me when it's back`.
- **Stores in another language:** every text setting holds one text for all shoppers.
  Ask the owner to write every state in their language, including **Text when
  subscribed**, **Text when notifications are blocked** and **Text after the shopper
  asks for an alert**. Otherwise some shoppers see English after they click.
- **Keep the turn off option.** On the Subscribe button, leave **Let subscribed shoppers
  turn notifications off** on. Notifications have no unsubscribe link, so this is the
  clearest way for shoppers to stop them.

## When a button does not show

Go through these in order:

1. **The app embed is off, or the store is password-protected.** Check both with
   `check_store_setup`. PingLane does not load on a password-protected store.
2. **The owner did not select Save** in the theme editor, or added the button to an
   unpublished theme.
3. **The badge says Theme not supported.** The theme is an older one without app blocks.
   The Product alert button cannot be used, so keep the bell on. A developer can still
   add a subscribe button with a few lines of code; see the JavaScript SDK docs.
4. **The Product alert button only:** the automation for the chosen size or color is
   off, the product uses a layout without the button, or this browser already holds 100
   open requests of that type.
5. **The shopper's browser cannot get notifications:** some in-app browsers, and Safari on
   iPhone and iPad outside a Home Screen web app. Both buttons hide themselves there.
6. **The owner is testing in a private or Incognito window.** No browser can subscribe
   there. Some hide the buttons. In Chrome and Edge the buttons show, but a click does not
   subscribe: the browser refuses by itself. Ask the owner to test in a normal window.

In the theme editor the Product alert button can hide again once PingLane loads, when
the automation for that product is off. Turn the automation on before styling it.

## What you can and cannot do

- **You can:** check the app embed (`check_store_setup`), turn the automations on or off
  (`set_automation_status`), and show or hide and style the bell
  (`update_automation_opt_in_widget`).
- **You cannot:** add, move or style the buttons, or see whether they are on the theme.
  Ask the owner to select **Check again** in PingLane and tell you what the badge says.

## Learn more

The PingLane help center has more on these pages: **Subscribe button**, **Price Drop and
Back in Stock**, **iPhone and iPad** and **JavaScript SDK**.

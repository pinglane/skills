---
name: pinglane-notification-preview
description: Show a Shopify store owner roughly how a PingLane push notification looks to shoppers in each browser and state - Chrome, Firefox and Safari on Windows and macOS, Chrome on Android, and iPhone or iPad - using sample pictures, and say what each browser shows or hides (large image, action buttons, how many lines of text). Use when the owner asks for a preview of a notification, asks how it looks on a phone, Mac or Windows, asks why the image or buttons do not show, or wants text that fits every browser.
---

# Show how a notification looks

Each browser draws a push notification its own way. The same notification can show a
large image on Windows and Android but not on a Mac, and buttons may sit behind an
**Options** menu. Use the sample pictures below to show the owner roughly what shoppers
will see, then explain the differences in plain words.

The pictures use example store data (the store **Northwind** and its **Hamilton Jacket**
sale), not the owner's notification. They are close to the real look, but the real look
also depends on the browser version and the shopper's device settings.

## How to answer a preview request

1. Get the notification first: `get_campaign`, `get_reminder` or `get_automation`, or the
   draft you are writing together. Note its title, message, icon, large image and action
   buttons.
2. Pick the pictures that match the owner's question. If they did not name a device,
   show Chrome on Windows and Chrome on Android first: they show the most (the large
   image and the action buttons). Then add a Mac picture, which shows the least.
3. Give the picture links, and say what changes with their own content: "Your title
   'X' goes where 'Hamilton Jacket is 20% off' is."
4. Say what each browser leaves out (see the table below), so nothing surprises them.
5. For an exact preview with their own text and images, send them to the notification
   editor in the PingLane app: its **Notification Preview** card shows each browser, and
   **Test Notification** sends the real notification to their own browser.
6. To see a real notification on their own device without opening the app, point them to
   the PingLane playground (see below).

If you can open images, open the picture to see it yourself. If you cannot, use the
written description under each link; it says everything the picture shows.

The full list, with the same descriptions, is also at
https://pinglane.com/agents/notification-previews/index.json

## Try it in your own browser

The PingLane playground at https://playground.pinglane.com/ sends a real test
notification to the browser it is opened in. It needs no store, no PingLane account and
no install, so anyone can use it, including owners who have not installed PingLane yet.

- They pick an example (cart reminder, back in stock, price drop, welcome, weekend
  sale) or write their own title and message, pick one of the sample pictures, and add
  up to 2 buttons.
- It shows a preview for Windows, Mac and Android, then **Send me a test notification**
  delivers it. The browser asks to show notifications first; they click **Allow**.
- To try it on a phone or another computer, they open the same link on that device. On
  an iPhone or iPad it shows the notification on the page instead, unless the playground
  was added to the Home Screen.

Suggest the playground when the owner wants to feel how a notification arrives, or to
check a title and message on their own phone. It does not save anything to their store,
so the notification still has to be created in PingLane. Owners who do not have PingLane
yet can install it from the Shopify App Store: https://apps.shopify.com/pinglane

## The pictures

### Computers

**Chrome on Windows, with a large image**
https://pinglane.com/agents/notification-previews/windows-chrome-with-image.png
The large image fills the top (2:1), then the store icon, title, message and domain, then
up to 2 action buttons side by side.

**Chrome on Windows, no large image**
https://pinglane.com/agents/notification-previews/windows-chrome.png
Store icon, title, message, domain and the action buttons.

**Firefox on Windows**
https://pinglane.com/agents/notification-previews/windows-firefox.png
Title, store icon, message and "via" the domain. No large image and no action buttons.

**Chrome on macOS** (four states)

| State | Picture | What the shopper sees |
| --- | --- | --- |
| When it arrives | https://pinglane.com/agents/notification-previews/macos-chrome-arrival.png | Chrome logo, title, domain, two lines of message, store icon on the right |
| Mouse over it | https://pinglane.com/agents/notification-previews/macos-chrome-hover.png | A close button at the top left; an arrow and an **Options** button replace the store icon |
| Options menu open | https://pinglane.com/agents/notification-previews/macos-chrome-options-menu.png | A small menu with the action buttons and Chrome's own **Settings** |
| Opened | https://pinglane.com/agents/notification-previews/macos-chrome-expanded.png | The store icon shown large, with the action buttons and **Settings** stacked below |

**Firefox on macOS** (four states, like Chrome, with "via" before the domain)

| State | Picture |
| --- | --- |
| When it arrives | https://pinglane.com/agents/notification-previews/macos-firefox-arrival.png |
| Mouse over it | https://pinglane.com/agents/notification-previews/macos-firefox-hover.png |
| Options menu open | https://pinglane.com/agents/notification-previews/macos-firefox-options-menu.png |
| Opened | https://pinglane.com/agents/notification-previews/macos-firefox-expanded.png |

**Safari on macOS**
https://pinglane.com/agents/notification-previews/macos-safari.png
Safari logo, title, "from" the domain and up to three lines of message. No store icon,
no large image, no action buttons. With the mouse over it, a close button appears:
https://pinglane.com/agents/notification-previews/macos-safari-hover.png

### Phones and tablets

**Chrome on Android, closed**
https://pinglane.com/agents/notification-previews/android-chrome-collapsed.png
Chrome logo, "Chrome • domain • now", the title, two lines of message, the store icon on
the right and a row of action buttons. Chrome adds **Unsubscribe** itself.

**Chrome on Android, opened**
https://pinglane.com/agents/notification-previews/android-chrome-expanded.png
When the shopper opens it with the arrow, the large image (2:1) shows under the message.

**iPhone and iPad (Safari or Chrome)**
https://pinglane.com/agents/notification-previews/ios-safari.png
The store icon, title, "from" the domain and up to three lines of message. No large image
and no action buttons. Only shoppers who added the store to their Home Screen get
notifications on iPhone and iPad.

## What each browser shows

| Browser | Large image | Action buttons | Title | Message |
| --- | --- | --- | --- | --- |
| Chrome on Windows | Yes, on top | Yes, side by side | 2 lines | 4 lines |
| Firefox on Windows | No | No | 2 lines | 4 lines |
| Chrome on macOS | No (store icon only) | Behind **Options**, or when opened | 1 line | 2 lines |
| Firefox on macOS | No (store icon only) | Behind **Options**, or when opened | 1 line | 2 lines |
| Safari on macOS | No | No | 1 line | 3 lines |
| Chrome on Android | Yes, when opened | Yes, in one row | 1 line | 2 lines |
| iPhone and iPad | No | No | 1 line | 3 lines |

Text past these limits is cut off with "…". These are about what the browsers show and
can differ a little between versions.

## Advice that follows from this

- Put the main point in the **title** and the first line of the **message**: on a Mac or
  a phone that may be all the shopper reads.
- Never put key information only in the **large image**: Macs, iPhones and Firefox on
  Windows do not show it.
- Keep **action buttons** short (one to three words). Many shoppers never see them, so
  the notification itself must open the right page (the landing URL).
- Pick a clear, square **icon**, such as the store logo. Chrome and Firefox show it, and
  macOS shows it large when the notification is opened. Safari on a Mac shows no icon,
  and iPhone and iPad show the store's Home Screen icon instead.

For writing the words themselves, use `pinglane-notification-copy`.

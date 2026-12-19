# PingLane plugin for AI assistants

Run web push notifications for your Shopify store from your AI assistant.

[PingLane](https://pinglane.com) sends web push notifications for Shopify stores.
Shoppers subscribe in two browser taps, with no email address or phone number, and your
notifications reach their phone or computer even after they close your store.

This plugin connects your AI assistant to your PingLane store and teaches it how
PingLane works, so it can help you:

- write and send **campaigns** to all subscribers or one segment,
- send a **1-to-1 Push** to one customer, such as "Your size is back",
- build **segments** from real subscriber data,
- tune **automations**: Welcome, Browse Reminder, Cart Recovery, Price Drop and Back in Stock,
- schedule one-time or repeating **reminders**,
- create and change **opt-in prompts** (words, theme color, display rules) and the
  blocked shoppers guide,
- add the **Subscribe button** and the **Product alert button** to your theme, step by step,
- show how a notification looks in **each browser**, on computers and phones,
- read **reports**: Sent, Views, Clicks, View Rate, CTR, Orders and Attributed Revenue.

Before your assistant sends a campaign to shoppers right away, sends one again, or sends
a notification to one customer, it shows you the notification and waits for your yes.
Before it deletes a campaign, segment, reminder or prompt, it names what will be deleted
and waits for your yes too. Other changes, such as
saving a draft or editing a prompt, happen straight away, and your assistant tells you
what changed.

## What's inside

| Part | What it does |
| --- | --- |
| PingLane MCP server | Tools that read and change your store's campaigns, 1-to-1 Pushes, segments, automations, reminders, opt-in prompts and reports. You sign in to PingLane and approve the connection. |
| Skills | Guides your assistant reads when a task needs them: writing notifications, campaigns, 1-to-1 Push, segments, automations, reminders, opt-in prompts, store buttons, notification previews and reports. |

## Install

You need PingLane installed on your Shopify store first. Get it from the
[Shopify App Store](https://apps.shopify.com/pinglane). To see how a notification looks
before you install, send yourself one from the
[PingLane playground](https://playground.pinglane.com/).

### Claude Code

```
/plugin marketplace add pinglane/skills
/plugin install pinglane@pinglane
```

Then ask something like "Show me my PingLane campaigns". Your browser opens so you can
sign in to PingLane and approve the connection.

### Codex

Run these in your terminal. The last one opens your browser so you can sign in to
PingLane and approve the connection.

```
codex plugin marketplace add pinglane/skills
codex plugin add pinglane@pinglane
codex mcp login pinglane
```

### Other assistants

Add the PingLane MCP server to your assistant with this address, and sign in when asked:

```
https://mcp.pinglane.com/mcp
```

The skills in [`plugins/pinglane/skills/`](plugins/pinglane/skills) follow the open Agent
Skills format, so assistants that support skills can use them too.

## Uninstall

### Claude Code

```
/plugin uninstall pinglane@pinglane
/plugin marketplace remove pinglane
```

### Codex

```
codex plugin remove pinglane@pinglane
codex plugin marketplace remove pinglane
```

### Other assistants

Remove the PingLane MCP server (`https://mcp.pinglane.com/mcp`) from your assistant's
MCP settings.

### Then revoke access in PingLane

Uninstalling removes PingLane from your assistant, but the connection you approved stays
active until you revoke it. In the PingLane dashboard, open
**Account menu → AI agents (MCP)** and click **Revoke** next to the connection.

## Your data and access

- You choose read-only or read-and-write access when you approve the connection.
- See and revoke every connection in the PingLane dashboard under
  **Account menu → AI agents (MCP)**.
- Tools never return shoppers' personal details. Reports are counts only. To send a 1-to-1
  Push, you give your assistant the customer's email or Shopify customer ID.
- Billing and plan changes stay in the PingLane dashboard.
- [Privacy policy](https://pinglane.com/legal/privacy-policy/)

## Learn more

- [PingLane documentation](https://docs.pinglane.com)
- [Report a bug or share an idea](https://github.com/pinglane/skills/issues/new/choose)
- [Report a security issue](SECURITY.md)

## License

[Apache License 2.0](LICENSE). "PingLane" and the PingLane logo are trademarks of
PingLane and are not covered by the license; see [NOTICE](NOTICE).

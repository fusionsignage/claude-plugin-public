---
name: screen-health
description: Use when the user asks whether their Fusion Signage screens are working, which screens are offline or have stopped checking in, what a particular screen is showing or playing right now, or wants a screenshot or a quick health check of one screen, a group, a tag or the whole network.
---

# Screen health

Answer "are my screens OK?" questions with the Fusion Signage tools. Most of this is read-only. Only commands sent to a screen change anything.

## Facts to get right

- A screen is identified by its **identity**: the short code shown on the screen (for example `ZKTQK99`). Users often give a name instead, so look it up.
- **Online or offline** is `deviceReport.health.connectivity` (`ONLINE` or `OFFLINE`). `lastSeen` is when it last checked in.
- `state.type` is what the screen is doing. It is often `UNKNOWN` and says nothing about whether the screen is online. Never report a screen as offline or broken because of `state.type`.
- In Claude apps that can show interactive cards, `screens_get` shows the user a **screen card**: online status, what it is playing, player and display details, groups, tags, licence and the latest screenshot. The result then says the user sees these details in a card. Where there's no card (for example in a terminal), the full details come back as text instead.
- Tools act on the user's default company. If the user names another company, find its ID with `companies_list` and pass it as `companyId` to every call.

## Steps

### Whole network, a tag or a group ("which screens are offline?")

1. Call `screens_list` with `limit: 50`. Narrow it when the user does: `tags` for a tag, `groupId` for a screen group (find the ID with `screen_groups_list`), `name` for a partial name.
2. `screens_list` has no online filter. Page with `offset` until a page returns fewer than `limit` screens, then filter on `deviceReport.health.connectivity` yourself.
3. Reply with the count first ("4 of 37 screens are offline"), then list the offline screens: name, identity and how long since `lastSeen` in plain words ("last seen 2 days ago"). Sort longest-offline first. If more than 15, show the 15 longest and say how many more.
4. If everything is online, say so in one line.
5. Answer from `screens_list` alone. Don't call `screens_get` for each screen in the list: each call can show its own card. Offer to look at one screen in detail instead.

### One screen ("what's on the reception screen?")

1. If the user gave a name, find the identity with `screens_list` and `name`. If several match, list them briefly and ask which one.
2. Call `screens_get` with the identity. Add `include: ["logs"]` when troubleshooting, or `["versions"]` when asked about app updates. Add `["screenshots"]` only when the result comes back as text (no card) and the user wants to see the screen; the card already shows the latest screenshot.
3. If the user sees a card, don't repeat what it shows. Answer their actual question in one or two lines and point out anything unusual (offline for a long time, nothing playing, licence expiring soon).
4. Without a card, reply in a few lines: online or offline (and last seen), what it is playing, and anything unusual.
5. Anything listed under `unsupported` is something this screen can't provide; say so plainly.

### A fresh screenshot

1. Check the latest screenshot first: the card shows it, or without a card use `screens_get` with `include: ["screenshots"]` and show that. Say when it was taken.
2. If the user wants a new one, call `screens_send_command` with `type: "TAKE_SCREENSHOT"`, then poll `screens_get_command` with the returned command `id` until its status is final. An offline screen can't take one; say so instead of sending it.

### Fixing a screen

Restarting, clearing the cache, turning the display off or updating the app change the screen. Suggest the command and send it with `screens_send_command` only after the user says yes. Before `UPGRADE_APPLICATION`, check `screens_get` (with `versions`) for the `APP::DOWNGRADE` capability. Without it the update can't be rolled back, so tell the user that before they agree.

## Finish

- Offer a portal link when it helps: `portal_link` with `page: "screen"` and the `identity`, or `page: "screens"` for the full list. Show it as a clickable link.
- Keep replies short and in plain words. Don't paste raw JSON, internal IDs the user didn't ask for, or every field.
- If a call says the account lacks permission or the company lacks a licence, tell the user rather than retrying.

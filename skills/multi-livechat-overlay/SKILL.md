---
name: multi-livechat-overlay
description: Design, write, debug and test one chat overlay for OBS that shows several platforms at once (YouTube, Twitch, TikTok, Kick and others) in a single design, built on Social Stream Ninja (SSN). Use this whenever the user streams to more than one platform and wants a combined, multistream or unified live chat overlay, wants the same chat design on every platform, asks to merge YouTube, Twitch and TikTok chat, or wants a custom SSN overlay, theme or template, including one that goes through SSN's "Import StreamElements / Streamlabs chat skin" importer or reports "No widget code found" there. Do not use for a single platform; for that use youtube-livechat-css, twitch-livechat-css or tiktok-livechat-overlay.
---

# Multi-platform Live Chat Overlay for OBS

The deliverable is one HTML file (`overlay.html`, theme included) that the user adds to OBS as a Browser Source. It is different in kind from the single-platform CSS skills in this package:

| | youtube-livechat-css / twitch-livechat-css | this skill |
|---|---|---|
| Who draws the chat | The platform's own popout page | This overlay page |
| What the theme styles | The platform's elements, which it can change | Our own elements, which never change |
| What the streamer must run | Nothing but OBS | OBS and Social Stream Ninja |
| Deliverable | A CSS file pasted into OBS | An HTML file added to OBS |

Social Stream Ninja (SSN, https://socialstream.ninja, free and open source) is a desktop app or browser extension that reads the chats and relays every message as one JSON shape. This overlay receives that feed through the bridge SSN documents for custom overlays and draws it. The skill does not talk to YouTube, Twitch or TikTok itself, so their logins, API quotas and TikTok's unofficial connection are SSN's job, not the theme's.

Bundled:
- `assets/overlay.html` — bridge, renderer, input sanitising, a demo mode that needs no SSN, and a starter theme.
- `assets/se-widget/` and `scripts/build_se_widget.py` — the same renderer as a StreamElements-format widget, for SSN's importer.
- `references/ssn-templates.md` — delivery routes, the importer's rules, and how to debug a real session. Read it before answering "how do I install this", "can this be an SSN template", or "it works in the browser but not in OBS".

## The order of work

Same order as `../youtube-livechat-css/SKILL.md` (installed beside this skill): brief, read the reference, mockup first, write the theme, test, motion after the look is approved, deliver. Differences:

1. **Brief.** Also settle: which platforms, whether a platform mark shows on each message, whether follows/joins/likes show, how many messages stay on screen, and which role each design in the reference belongs to (a frame labelled "membership" may be meant for moderators: ask, do not infer). Tell the user early that SSN must run during the stream; if that is not acceptable, the answer is a separate CSS theme per platform, and TikTok cannot be done at all.
2. **Mockup.** Open `assets/overlay.html?demo` — it already is a working mockup. The demo panel has a checkbox per platform: tick the ones the streamer uses, and it prints the `?only=` value to put in the OBS URL. Restyle a copy and show it; no separate mockup page is needed.
3. **Write the theme.** Copy `assets/overlay.html` into the user's theme folder and edit only the `<style id="theme">` block. Put embedded artwork (data URIs as custom properties) in a separate `<style id="assets">` block so the theme stays readable; the build script picks up both. Touch the script only when the design needs an element the structure below does not have, and then add to `render()` rather than restructure it.
4. **Test.** `?demo` for the look, `?demo=all` to fill the list, `?selftest` then read the console for failed assertions. Then test once against a real SSN session (below). The demo proves the design, not the connection.
5. **Deliver** by the route that fits the user (below).

## Element structure

Every message is one `.msg` inside `#chat`. Parts appear only when the message has them.

```
.msg  [data-platform] [data-kind] [data-role] [data-event]   (.no-avatar when there is no avatar)
├ img.msg-avatar          only when the platform sends one
├ .msg-head
│  ├ .msg-platform        empty box, coloured per platform by --platform
│  ├ .msg-name
│  ├ .msg-badges > img    platform badge images
│  └ .msg-sub             membership tenure, "gifted by …"
├ .msg-amount             "$5.00", "100 bits", "5 coins"
├ .msg-body               the text, with emote <img> inside
└ img.msg-image           an image or GIF sent as the message
```

| Attribute | Values |
|---|---|
| `data-platform` | SSN's source id in lower case: `youtube`, `twitch`, `tiktok`, `kick`, `facebook`, … |
| `data-kind` | `chat`, `donation` (has an amount), `membership`, `event` (follow, join, raid, …) |
| `data-role` | space-separated, so use `~=`: `host`, `mod`, `vip`, `bot`, `member`; or `viewer` |
| `data-event` | SSN's event name when there is one, e.g. `follow`, `followed` |

Unlike the single-platform themes, roles and kinds mean the same on every platform, so one rule styles the moderator everywhere. To style one platform differently, add `[data-platform="…"]`.

What each platform can report differs and CSS cannot fix that: TikTok has gifts (as coin amounts), follows, joins and likes, and a moderator flag that SSN sends as `moderator` rather than `mod` (the renderer accepts both); Twitch read from the page has no follow events; YouTube memberships and Super Chats arrive as `membership` and `donation`. SSN's field names are not guessable from demo data, so when a role or kind never shows up with a real session, log the keys of a real payload before blaming the theme. Design the shared look first and treat platform extras as optional.

## The browser inside OBS is old

OBS embeds its own Chromium: around version 103 in OBS 30 and older, much newer from OBS 31. A CSS feature that is too new does not error, it is silently ignored, so the overlay looks right in a desktop browser and wrong in OBS. Stay with what Chromium 103 has:

- No `:has()`, no individual `rotate:` / `translate:` / `scale:` properties (use `transform`), no CSS nesting, no `@container`.
- Where a parent must react to a child, have `render()` set a class, as it does with `.no-avatar`.

`build_se_widget.py` warns about these in the theme.

Names and messages contain emoji and scripts the theme font does not have. Put emoji fonts in the stack before the generic family (`"Theme Font", "Segoe UI Emoji", "Apple Color Emoji", "Noto Color Emoji", serif`): without them a joined emoji can fall apart into its pieces because a text font claims one half.

## Settings

`CONFIG` at the top of the script, each overridable in the URL:

| Setting | URL | Meaning |
|---|---|---|
| `session` | `?session=` | The SSN session ID. Required outside demo mode. |
| `password` | `?password=` | Only if the SSN session has one. |
| `only` | `?only=tiktok,twitch` | Show only these platforms. Empty shows all. |
| `hideEvents` | `?hideevents` | Drop follows, joins, likes. |
| `maxMessages` | `?max=` | Messages kept in the page (default 30). |
| `lifetime` | `?lifetime=` | Seconds before a message fades out; 0 keeps it. |

The session ID is a secret: whoever has it can read the feed. Do not put a real one in a file that is committed, shared as a sample, hosted, or shown in a screenshot. For a delivered file, leave `session` empty and have the streamer pass it in the OBS URL, or fill it in on their machine.

## Connecting to a real session

1. The streamer installs SSN (desktop app or Chrome extension), adds their chat sources, and copies the session ID from SSN.
2. OBS → Browser Source → URL `file:///C:/path/to/overlay.html?session=<ID>`, with "Local file" unticked: that checkbox drops the query string, so the overlay would have no session and stay blank. Width and height are the chat area, not the canvas.
3. Send a chat message on each platform and confirm each appears. SSN and its source pages must stay open for the whole stream. After editing the file, use "Refresh cache of current page" in the source's properties.

The bridge URL in `assets/overlay.html` is the one from SSN's own `sampleoverlay.html`. Treat that file as the reference and do not rewrite the URL from memory: a variant that looked equivalent (`&view=` in place of `&push … &autostart`) loaded without error and never joined the room.

If nothing arrives, or it arrives in a browser but not in OBS, follow "Debugging a real session" in `references/ssn-templates.md` before changing the theme.

## Delivery routes

Details and the importer's rules are in `references/ssn-templates.md`. In short:

- **Local file**: the `file:///…?session=ID` URL above. Fine for one PC.
- **Hosted URL**: put `overlay.html` on any static host and give the streamer `https://…/overlay.html?session=ID`. Best for client work.
- **SSN importer package**: `python scripts/build_se_widget.py path/to/overlay.html` writes an `se-widget/` folder the streamer loads through SSN's "Import StreamElements / Streamlabs chat skin". The importer rejects `overlay.html` itself with "No widget code found", by design; the package is what it wants. The same package installs in StreamElements.

A custom theme cannot be added to SSN's built-in "Overlay theme options" list.

## Safety rules that must survive every theme

Chat text is written by strangers. `render()` puts names in with `textContent`, passes HTML messages through `safeHtml()` (text and http(s)/raster images only) and image URLs through `safeSrc()`. Do not replace these with `innerHTML`, and do not widen them to make a design easier. `?selftest` asserts both. The widget in `assets/se-widget/js.txt` carries the same functions for the same reason.

## Limits to state at delivery

- The connection to SSN was only tested if a real session was used; say which it was, and which message kinds and roles were actually seen arriving. This package's own checks run in demo mode.
- SSN must be running; the overlay is blank without it.
- Message removal, timeouts and bans are not mirrored by `overlay.html`: a deleted message stays until pushed out. The importer package does mirror deletions and clear-chat from the SSN dock.
- `overlay.html` has SSN's iframe bridge only, not its `&server` mode, which SSN says a local file in OBS 31+ may need.
- The feed passes through SSN's relay (VDO.Ninja infrastructure); the overlay needs internet access even as a local file.
- For the importer route: Live Preview, the download and OBS are the streamer's to confirm, because the session ID is theirs to enter, and the downloaded file contains that ID.

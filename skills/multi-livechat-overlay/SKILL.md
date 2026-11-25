---
name: multi-livechat-overlay
description: Design, write, debug and test one chat overlay for OBS that shows several platforms at once (YouTube, Twitch, TikTok, Kick and others) in a single design, built on Social Stream Ninja. Use this whenever the user streams to more than one platform and wants a combined, multistream or unified live chat overlay, wants the same chat design on every platform, or asks to merge YouTube, Twitch and TikTok chat. Do not use for a single platform: use youtube-livechat-css, twitch-livechat-css or tiktok-livechat-overlay.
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

Bundled: `assets/overlay.html` — bridge, renderer, input sanitising, a demo mode that needs no SSN, and a starter theme.

## The order of work

Same order as `../youtube-livechat-css/SKILL.md` (installed beside this skill): brief, read the reference, mockup first, write the theme, test, motion after the look is approved, deliver. Differences:

1. **Brief.** Also settle: which platforms, whether a platform mark shows on each message, whether follows/joins/likes show, and how many messages stay on screen. Tell the user early that SSN must run during the stream; if that is not acceptable, the answer is a separate CSS theme per platform, and TikTok cannot be done at all.
2. **Mockup.** Open `assets/overlay.html?demo` — it already is a working mockup. The demo panel has a checkbox per platform: tick the ones the streamer uses, and it prints the `?only=` value to put in the OBS URL. Restyle a copy and show it; no separate mockup page is needed.
3. **Write the theme.** Copy `assets/overlay.html` into the user's theme folder and edit only the `<style id="theme">` block. Touch the script only when the design needs an element the structure below does not have, and then add to `render()` rather than restructure it.
4. **Test.** `?demo` for the look, `?demo=all` to fill the list, `?selftest` then read the console for failed assertions. Then test once against a real SSN session (below). The demo proves the design, not the connection.

## Element structure

Every message is one `.msg` inside `#chat`. Parts appear only when the message has them.

```
.msg  [data-platform] [data-kind] [data-role] [data-event]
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
| `data-event` | SSN's event name when there is one, e.g. `follow` |

Unlike the single-platform themes, roles and kinds mean the same on every platform, so one rule styles the moderator everywhere. To style one platform differently, add `[data-platform="…"]`.

What each platform can report differs and CSS cannot fix that: TikTok has gifts (as coin amounts), follows, joins and likes but no moderator or member flags in most cases; Twitch read from the page has no follow events; YouTube memberships and Super Chats arrive as `membership` and `donation`. Design the shared look first and treat platform extras as optional.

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

The session ID is a secret: whoever has it can read the feed. Do not put a real one in a file that is committed, shared as a sample, or shown in a screenshot. For a delivered file, leave `session` empty and have the streamer pass it in the OBS URL, or fill it in on their machine.

## Connecting to a real session

1. The streamer installs SSN (desktop app or Chrome extension), adds their chat sources, and copies the session ID from SSN.
2. OBS → Browser Source → URL `file:///C:/path/to/overlay.html?session=<ID>`. OBS's "Local file" checkbox drops the query string, so either use the `file:///` URL form or write the ID into `CONFIG.session` and tick "Local file".
3. Send a chat message on each platform and confirm each appears. SSN and its source pages must stay open for the whole stream.

If nothing arrives: check the session ID, then open SSN's own `dock.html?session=<ID>` — if messages show there but not here, the fault is in this page; if not, it is in SSN's capture.

## Safety rules that must survive every theme

Chat text is written by strangers. `render()` puts names in with `textContent`, passes HTML messages through `safeHtml()` (text and http(s)/raster images only) and image URLs through `safeSrc()`. Do not replace these with `innerHTML`, and do not widen them to make a design easier. `?selftest` asserts both.

## Limits to state at delivery

- The connection to SSN was only tested if a real session was used; say which it was. This package's own checks run in demo mode.
- SSN must be running; the overlay is blank without it.
- Message removal, timeouts and bans on the platforms are not mirrored here: a deleted message stays until pushed out.
- The feed passes through SSN's relay (VDO.Ninja infrastructure); the overlay needs internet access even as a local file.

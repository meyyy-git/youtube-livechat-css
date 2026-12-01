---
name: tiktok-livechat-overlay
description: Design, write, debug and test a chat overlay for TikTok LIVE shown in OBS, built on Social Stream Ninja (SSN). Use this whenever the user wants a custom TikTok live chat, comment or gift overlay for a streamer or VTuber, wants an existing YouTube or Twitch chat design on TikTok, asks whether TikTok chat can be themed with CSS, asks about doing it with TikFinity or restyling a TikFinity widget, or reports TikTok emotes showing as text like [wow]. Do not use for YouTube (youtube-livechat-css), Twitch (twitch-livechat-css) or several platforms in one overlay (multi-livechat-overlay).
---

# TikTok LIVE Chat Overlay for OBS

TikTok is not like YouTube or Twitch, and the user must hear this before any design work:

- **There is no popout chat page**, so the "paste a CSS file into OBS" method of the other skills cannot work.
- **There is no public TikTok API for reading LIVE chat.** Every tool reads it through an unofficial connection that TikTok can break or restrict at any time. A TikTok overlay can stop working through no fault of the theme, and nobody can promise a fix date.

So the deliverable is an HTML overlay file fed by Social Stream Ninja (SSN), exactly as in the `multi-livechat-overlay` skill, limited to TikTok.

## How to work

This skill has no assets of its own. Follow `../multi-livechat-overlay/SKILL.md` (installed beside this skill) from start to finish and use its `assets/overlay.html`, with these changes:

1. Set `only: ['tiktok']` in `CONFIG`, so nothing else can appear even if the streamer adds other sources to SSN later.
2. Hide the platform mark (`.msg-platform { display: none; }`): with one platform it says nothing.
3. Design for what TikTok sends, below, not for what YouTube sends.

Delivery routes (local file, hosted URL, SSN's importer) and real-session debugging are the same as for any SSN overlay: see `../multi-livechat-overlay/references/ssn-templates.md`.

## What TikTok sends

| On TikTok | In the overlay |
|---|---|
| Comment | `.msg[data-kind="chat"]` |
| Gift | `.msg[data-kind="donation"]`, amount in `.msg-amount` as a coin total ("5 coins"), gift name in the text |
| Follow, share, join | `.msg[data-kind="event"]`, with `data-event` naming it when SSN supplies one (a follow was seen as `followed`) |
| Like bursts | An event, and frequent: hide them (`hideEvents`) or style them very quietly |
| Avatar | Usually present (`chatimg`), so `img.msg-avatar` matters more here than on YouTube. Hide it when the design has none. |
| Moderator | SSN sends `moderator: true/false` on each comment and the renderer maps it to `data-role~="mod"` |

A real TikTok comment from SSN (November 2026) carried these fields: `chatname`, `chatmessage`, `textonly` (false: the message is HTML), `chatimg`, `chatbadges` (some comments), `moderator`, `membership`, `userid`, `type: "tiktok"`. Use this as a starting expectation, not a contract: log a real payload when something does not match.

Things that go wrong on TikTok specifically:

- **Moderator styling.** The flag exists, but TikTok's unofficial feed is not reliable enough to promise it. State at delivery whether a real moderator comment was seen in the moderator style.
- **TikTok's own emotes arrive as text.** The built-in emote set is sent as shortcodes in square brackets (`[wow]`, `[smile]`, `[laughwithtears]`), not as images, and the template shows them as typed. If the user wants them drawn, map the shortcodes in `render()` to Unicode emoji or to images the user supplies; do not hotlink guessed TikTok CDN URLs, which are not stable. Ordinary Unicode emoji already work.
- **Names are full of emoji and decorative letters.** Put emoji fonts in the font stack (see the multi skill) and expect a few characters no font has.

Not available, so do not design for them: memberships and member badges in the YouTube sense, Super Chat tiers and their colours, and older comments (only what arrives while SSN is connected is shown).

TikTok chat is fast and short (a comment is at most about 150 characters, so a line clamp is rarely needed). Keep `maxMessages` low (10–15), consider `lifetime` so the overlay empties when chat is quiet, and make gifts the visual high point since they are the platform's main paid action. Vertical streams are common: ask for the canvas size (1080 × 1920 is typical) and where the phone UI leaves room.

## Connecting TikTok in SSN

This is setup on the streamer's machine; describe it, do not do it for them.

1. In SSN, add TikTok as a source and start the LIVE.
2. SSN reaches TikTok in one of two ways: a signed connection through a third-party signing service, which has per-IP rate limits, or a page-capture mode that loads the LIVE page itself. If the signed mode reports a rate limit or stops connecting, switch to page capture. SSN's notes: https://socialstream.ninja/docs/tiktok-signing.html and https://socialstream.ninja/docs/supported-sites.html
3. Test with a real comment and a real gift before relying on it. Demo mode proves the design only.

## If the user asks about TikFinity

TikFinity is the other common TikTok LIVE tool, and users ask whether the design can move there.

- **A TikFinity widget link cannot be themed.** `widgets.tikfinity.com/<token>` is a shell page that loads the real chat widget in a cross-origin iframe and feeds it by `postMessage`. OBS Custom CSS reaches the shell only, and the built-in chat widget has no custom-CSS setting, only colours, font and size per role.
- **Do not read the widget's data yourself.** Fetching TikFinity's internal API with the user's widget token is using a private interface with their credential; leave it alone.
- **What does work** is the TikFinity desktop app, which exposes a local Event API at `ws://localhost:21213`. Each frame is `{event, data}` with `event` one of `chat`, `gift`, `follow`, `share`, `like`, `subscribe` and others, and `data` in TikTok-Live-Connector form (`uniqueId`, `nickname`, `comment`, `isModerator`, `profilePictureUrl`; gifts: `giftName`, `repeatCount`, `diamondCount`, `giftType`, `repeatEnd`). A streak gift sends a frame per tap: draw it only when `giftType === 1` has `repeatEnd` true. An overlay can connect a `WebSocket` there and map each frame to the shape `render()` already takes. The app must run on the OBS machine.
- Moving to TikFinity does not fix emote shortcodes: its own widget shows `[wow]` as text too.

If the goal is only the designed look, SSN is the shorter path; say so.

## Deliver

Everything in the multi-livechat-overlay "Limits to state at delivery", plus, in plain words: the TikTok connection is unofficial and may break; SSN must stay open with the TikTok source connected; and which of comment, gift, follow, like and a moderator comment were actually seen arriving from a real LIVE and which were only seen in demo mode.

---
name: tiktok-livechat-overlay
description: Design, write, debug and test a chat overlay for TikTok LIVE shown in OBS, built on Social Stream Ninja. Use this whenever the user wants a custom TikTok live chat, comment or gift overlay for a streamer or VTuber, wants an existing YouTube or Twitch chat design on TikTok, or asks whether TikTok chat can be themed with CSS. Do not use for YouTube (youtube-livechat-css), Twitch (twitch-livechat-css) or several platforms in one overlay (multi-livechat-overlay).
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

## What TikTok sends

| On TikTok | In the overlay |
|---|---|
| Comment | `.msg[data-kind="chat"]` |
| Gift | `.msg[data-kind="donation"]`, amount in `.msg-amount` as a coin total ("5 coins"), gift name in the text |
| Follow, share, join | `.msg[data-kind="event"]`, with `data-event` naming it when SSN supplies one |
| Like bursts | An event, and frequent: hide them (`hideEvents`) or style them very quietly |
| Avatar | Usually present, so `img.msg-avatar` matters more here than on YouTube |

Not available, so do not design for them: memberships and member badges in the YouTube sense, Super Chat tiers and their colours, a reliable moderator flag, and older comments (only what arrives while SSN is connected is shown).

TikTok chat is fast and short. Keep `maxMessages` low (10–15), consider `lifetime` so the overlay empties when chat is quiet, and make gifts the visual high point since they are the platform's main paid action. Vertical streams are common: ask for the canvas size (1080 × 1920 is typical) and where the phone UI leaves room.

## Connecting TikTok in SSN

This is setup on the streamer's machine; describe it, do not do it for them.

1. In SSN, add TikTok as a source and start the LIVE.
2. SSN reaches TikTok in one of two ways: a signed connection through a third-party signing service, which has per-IP rate limits, or a page-capture mode that loads the LIVE page itself. If the signed mode reports a rate limit or stops connecting, switch to page capture. SSN's notes: https://socialstream.ninja/docs/tiktok-signing.html and https://socialstream.ninja/docs/supported-sites.html
3. Test with a real comment and a real gift before relying on it. Demo mode proves the design only.

## Deliver

Everything in the multi-livechat-overlay "Limits to state at delivery", plus, in plain words: the TikTok connection is unofficial and may break; SSN must stay open with the TikTok source connected; and which of comment, gift, follow and like were actually seen arriving from a real LIVE and which were only seen in demo mode.

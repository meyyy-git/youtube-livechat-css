---
name: twitch-livechat-css
description: Design, write, rework, debug and test a single-file CSS theme for Twitch chat shown as an OBS browser source. Use this whenever the user wants a custom Twitch chat or livechat overlay for a streamer or VTuber, gives a banner, logo, model sheet or Figma design to turn into a Twitch chat theme, asks for sub, resub, gift or announcement lines to be styled, or reports that a Twitch chat theme looks wrong in OBS. Do not use for YouTube chat (use youtube-livechat-css), TikTok (use tiktok-livechat-overlay) or one overlay for several platforms (use multi-livechat-overlay).
---

# Twitch Chat CSS for OBS

The deliverable is one CSS file the user pastes into the Custom CSS field of an OBS Browser Source that points at `https://www.twitch.tv/popout/<channel>/chat`. No HTML and no JavaScript reach OBS: everything is done by restyling Twitch's own elements.

This skill bundles:

- `assets/starter.css` — the part every theme repeats: transparent page, hidden Twitch chrome, role hooks. Checked against a live popout chat.
- `assets/twitch-chat-tester/index.html` — a local page with Twitch's real element structure for every line type.
- `references/twitch-chat-elements.md` — selector guide and what Twitch does differently from YouTube.

## The order of work

The order is the same as in the `youtube-livechat-css` skill, which this package installs beside this one (`../youtube-livechat-css/SKILL.md`): brief, read the reference, mockup first, write the CSS, test, motion only after the look is approved, deliver. Read its "The order of work", "Motion" and "Deliver" sections and its `assets/mockup-template.html`; they apply unchanged. Only the selectors, the tester and the limits below are different. When the same design already exists as a YouTube theme, port the look and re-derive every selector from `references/twitch-chat-elements.md`; no YouTube selector matches anything on Twitch.

## What is different on Twitch

Read `references/twitch-chat-elements.md` before the first selector. The points that change a design:

- **Only named classes and data attributes are stable.** `chat-line__message`, `chat-badge`, `text-fragment`, `data-a-target="…"`, `data-test-selector="…"` have lasted for years. Class names like `Layout-sc-1xcs6mc-0` or `glFavL` are generated per build: a theme that selects them breaks without warning. Most wrappers carry only generated names, so reach them through a named ancestor or with `:has()`.
- **A message carries no role.** YouTube writes `author-type="moderator"` on the message; Twitch writes nothing. The only signal is the badge image's `alt` text, so every role rule is `.chat-line__message:has(.chat-badge[alt^="Moderator"])`. A chatter with no badge is a plain viewer. `:has()` needs OBS 31 or newer (Chromium 105+); say so at delivery, and on an older OBS every chatter falls back to the viewer style.
- **The chatter picks the name colour.** It is an inline `style="color: …"` on `.chat-author__display-name`. Decide in the brief whether the theme keeps it (the Twitch custom) or forces its own with `color: … !important`.
- **Name and message are one inline run**: badges, name, a `": "` span, then the body. A name tag above a bubble means turning the name container and the body into blocks and hiding the colon span; the commented block in the starter does it.
- **There are no cards.** Twitch has no Super Chat or membership card. Sub, resub, gift and reward lines are one element, `[data-test-selector="user-notice-line"]`: a sentence written by Twitch plus, optionally, an ordinary chat line with the subscriber's own message. Bits arrive as ordinary messages with cheer emotes inside. A design drawn for YouTube's cards needs one "notice" style here, not five.
- **Emotes are the content.** Messages are often nothing but emotes, 28 px tall in a 22 px line. Leave room for them and test an emote-only message.

## Visibility rules

Settle these in the brief; the defaults are what the starter does.

| Item | Default |
|---|---|
| Header, input, pinned message, hype train and leaderboard cards, "Welcome to the chat room" | Hidden |
| Reply button, timestamp, hover highlight | Hidden |
| Badges | Shown (they are the only role marker a viewer recognises); hide `.chat-badge` only when the theme marks roles another way |
| Sub, resub, gift, reward and announcement lines | Shown, one shared notice style |
| "Replying to @name" line above a reply | Shown small; hide with the first child of `.chat-line__message-container` when the design has no room |
| Deleted messages | Twitch replaces the text with `<message deleted>` itself; nothing to do |

## Testing

1. Open `assets/twitch-chat-tester/index.html` in a browser, load the theme with the file picker (or `?css=<path>&all`), and send every kind. `T.send(kind, { name, message })` and `T.all()` work from the console; `T.kinds` lists the kinds. With the Name field empty each chat line is signed with its role.
2. The tester rebuilds Twitch's look from computed styles; it does not load Twitch's stylesheet. Before delivery, check the theme once on a real popout chat: open `https://www.twitch.tv/popout/<any live channel>/chat` in a browser, and add the CSS with the devtools (or load it in OBS). A busy channel shows subs and announcements within a minute or two.
3. The gift-sub line in the tester was not seen live when it was built; its structure is assumed from the other notices. Treat gift styling as unverified until seen on a stream.

There is no headless check script for Twitch yet. Say so at delivery instead of implying one ran.

## Deliver

Report the file path, the browser source URL form, what shows and hides, whether name colours are the chatters' own, the OBS version `:has()` needs, the size tested, and what was not verified (OBS itself, a real chat, gift subs).

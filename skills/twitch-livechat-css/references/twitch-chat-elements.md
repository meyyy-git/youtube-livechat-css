# Twitch chat elements

Read from a live popout chat (`https://www.twitch.tv/popout/<channel>/chat`) in November 2026. `<div>` with no class shown below means the element only has generated class names; do not select those.

## The page

```
body
└ #root … .stream-chat
   ├ .stream-chat-header                         "Stream Chat" bar
   └ section.chat-room
      └ .chat-room__content
         ├ .chat-list--default                   the list (.chat-list--other on some layouts)
         │  ├ <div>                               hype train, pinned message, leaderboard cards
         │  └ <div>
         │     └ .scrollable-area
         │        └ .chat-scrollable-area__message-container   role="log", one child per line
         ├ .chat-room__notifications
         ├ .chat-input
         └ .chat-room__viewer-card
```

The root element carries `tw-root--theme-dark` or `tw-root--theme-light`. Backgrounds come from variables such as `--color-background-base`; setting those to `transparent` clears wrappers that have no stable name.

## A chat line

Each child of the message container is two generated wrappers around:

```
.chat-line__message                               role="group" data-a-target="chat-line-message"
└ <div>
   ├ .chat-line__message-highlight                hover background
   ├ .chat-line__message-container
   │  ├ <div>                                     empty, or the "Replying to @name: …" line (a <p> inside)
   │  └ <div>
   │     └ .chat-line__no-background
   │        └ <div>                               one inline run:
   │           ├ .chat-line__username-container
   │           │  ├ <span>                        badges: button[data-a-target="chat-badge"] > img.chat-badge
   │           │  └ .chat-line__username
   │           │     └ .chat-author__display-name       inline style="color: …"
   │           │       (+ .chat-author__intl-login for non-Latin names)
   │           ├ span[aria-hidden="true"]         ": "  (a single space for /me messages)
   │           └ [data-a-target="chat-line-message-body"]
   └ .chat-line__icons                            reply button
```

Twitch's own sizes: line `padding: 4px 16px`, text 14px/22px Inter, name weight 700, badge 14 × 14 with `margin: 0 3px 1.5px 0`, emote 28 × 28.

**Placing an icon beside the message.** Anchor it to the message run, not to a fixed offset from the top of the line. The first `<div>` in `.chat-line__message-container` holds the "Replying to @name: …" line on replies, so on those lines the message starts one line lower and an icon placed with a fixed `top` on `.chat-line__message` sits beside the reply text instead. Put the icon on `.chat-line__no-background` (give it `position: relative`) or on `[data-a-target="chat-line-message-body"]`. The same mistake bit a YouTube theme: there, invisible text between the name and the message took a line of its own after a YouTube update, and only OBS showed it.

### Inside the message body

| Part | Selector |
|---|---|
| Text | `.text-fragment` / `[data-a-target="chat-message-text"]` |
| Emote | `.chat-line__message--emote-button` wrapping `img.chat-line__message--emote` (the `alt` is the emote name) |
| @mention | `.mention-fragment` / `[data-a-target="chat-message-mention"]` |
| Link | `a.link-fragment` |
| /me message | the body has class `chat-line__message-body--italicized` |
| Highlighted message (channel points) | the body has class `chat-line__message-body--highlighted` |

## Roles

There is no role attribute. Read the badge `alt`, which always ends in " badge":

| Role | Selector on `.chat-line__message` |
|---|---|
| Broadcaster | `:has(.chat-badge[alt^="Broadcaster"])` |
| Moderator | `:has(.chat-badge[alt^="Moderator"])`, also `alt^="Lead Moderator"` |
| VIP | `:has(.chat-badge[alt^="VIP"])` |
| Subscriber | `:has(.chat-badge[alt*="Subscriber"])` — the alt is like `9-Month Subscriber (9-Month Badge) badge`; founders have `alt^="Founder"` |
| Verified / partner | `:has(.chat-badge[alt^="Verified"])` |
| Viewer | none of the above |

A chatter can hold several at once (moderator and subscriber is common). CSS applies the last matching rule, so write the rules from least to most important: subscriber, VIP, moderator, broadcaster. Most other badges (Prime, gift counts, event badges) are decoration and say nothing about the role.

The alt text is English on a popout opened without a logged-in account, which is what an OBS browser source is. A logged-in browser set to another language shows translated alts; test in the state OBS will be in.

## Notices: sub, resub, gift, reward

```
<div>                                             generated wrapper
├ <div style="background: var(--color-border-brand)">    coloured bar (--color-border-quote for rewards)
└ [data-test-selector="user-notice-line"]
   ├ <div> … <p>                                  Twitch's sentence; names in .chatter-name, bold parts in <span>
   └ [data-a-target="chat-resubscription-message__custom-message"]     only when the subscriber wrote something
      └ .chat-line--inline.chat-line__message     an ordinary chat line
```

- The bar has no class: `:has(> [data-test-selector="user-notice-line"]) > div[style*="--color-border"]`.
- A reward line has `.channel-points-reward-line__icon` inside the sentence.
- The sentence is Twitch's text and cannot be reworded by CSS, only restyled or hidden.

## Announcements

`.announcement-line` with a colour modifier (`.announcement-line--purple`, `--blue`, `--green`, `--orange`, or primary) wraps a header row and an ordinary `.chat-line__message`.

## Seen but not mapped

Gift-sub lines, raids, bits cheers with an amount, and watch-streak lines were not captured while this guide was written. They use `user-notice-line` or ordinary messages as far as is known; confirm on a live stream before styling them specially.

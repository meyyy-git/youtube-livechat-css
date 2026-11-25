# youtube-livechat-css-skill

Installs four Agent Skills for building live chat overlays for OBS browser sources:

| Skill | Platform | Deliverable |
|---|---|---|
| `$youtube-livechat-css` | YouTube | One CSS file pasted into OBS, restyling YouTube's popout chat |
| `$twitch-livechat-css` | Twitch | One CSS file pasted into OBS, restyling Twitch's popout chat |
| `$tiktok-livechat-overlay` | TikTok LIVE | One HTML overlay fed by [Social Stream Ninja](https://socialstream.ninja) |
| `$multi-livechat-overlay` | Several at once | One HTML overlay fed by Social Stream Ninja |

TikTok has no popout chat and no public chat API, so it cannot be themed with CSS alone; the last two skills draw the chat themselves from Social Stream Ninja's feed. The four are always installed together because they share one workflow.

The YouTube skill includes a scoped element guide for current YouTube chat renderers, nested IDs, role states, membership gifts, Send Gift, Super Chat, and Super Sticker.

It also bundles a local tester built from YouTube's real element structure and base CSS, a starter stylesheet, a mockup template, a list of known pitfalls, and a headless check that runs a theme through every message type.

```bash
npx youtube-livechat-css-skill
```

The interactive checkbox supports Codex, Claude Code, Cursor, Gemini CLI, OpenCode, and GitHub Copilot. Move with Up/Down, toggle with Space, select all with A, and install with Enter.

For non-interactive installs, pass target flags:

```bash
npx youtube-livechat-css-skill --codex --claude
npx youtube-livechat-css-skill --all
```

Run again with `--force` to update existing installations:

```bash
npx youtube-livechat-css-skill --all --force
```

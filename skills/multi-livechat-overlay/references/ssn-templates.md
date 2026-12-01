# Handing the overlay over: file, hosted URL, or SSN "template"

Read this when the user asks how to install the overlay, wants it "as an SSN template", tried SSN's importer, or the overlay works in a browser but not in OBS. Facts here were checked against SSN's source and docs in November 2026; SSN changes, so re-check anything that no longer matches.

## What SSN's menu actually offers

- **Overlay theme options** is a fixed list of SSN's built-in themes. A custom design cannot be added to that list, except by a pull request to SSN's `themes/` folder, which publishes the design and its artwork under GPLv3. Rarely right for client work.
- **"AI-friendly starter templates"** means: copy SSN's `sampleoverlay.html`, restyle it, use the result as a standalone HTML file. `assets/overlay.html` in this skill is that kind of file.
- **Import StreamElements / Streamlabs chat skin** converts a StreamElements-format chat widget into an OBS file. It does not accept a finished SSN overlay.

CSS-only restyling of SSN's own overlay page (OBS Custom CSS, `&css=`, `&b64css=`) is limited: `sampleoverlay.html` marks a message with its platform and name only, not its role, so a design that treats moderators or members differently cannot be done that way.

## Three ways to deliver

| Route | What the streamer does | Use when |
|---|---|---|
| Local file | OBS Browser Source URL `file:///C:/path/overlay.html?session=ID`, "Local file" unticked | One streamer, one PC |
| Hosted URL | OBS URL `https://your-host/theme/overlay.html?session=ID` | Client work: one link, updates reach everyone, no local-file quirks |
| Importer package | Imports the `se-widget` folder in SSN, downloads an OBS HTML, ticks "Local file" | The streamer wants SSN's own import flow, or the same skin in StreamElements |

Hosting needs nothing special: the overlay is one static file (GitHub Pages, Cloudflare Pages, any web server). Never put a session ID in a hosted file.

SSN's theme notes say a local file in OBS v31 or newer may need SSN's `&server` mode (chat through SSN's websocket relay instead of the VDO.Ninja iframe bridge). `assets/overlay.html` has the bridge only. If chat shows in a browser but not in OBS, suspect this first and offer the hosted URL or the importer package, both of which avoid it.

## The importer package

Build it from the themed overlay, so the theme stays in one file:

```
python <skill>/scripts/build_se_widget.py path/to/overlay.html
```

This writes `se-widget/` beside the overlay: `css.txt` (regenerated every run from `<style id="assets">` and `<style id="theme">`), and `html.txt`, `js.txt`, `fields.txt` copied from `assets/se-widget/` on the first run only. It also copies the overlay's web-font `<link>` tags into `html.txt` and reports the two things below that break an import.

The starter `js.txt` draws the same `.msg` structure as the overlay, so the theme needs no changes. Differences from the overlay: there is no `.msg-sub`, no `data-event`, and `data-kind` is only `chat`, `donation` or `event` (a membership message arrives as chat from a `member`). Avatars exist only through the importer, which passes SSN's original payload along.

**What makes the importer answer "No widget code found":**
- A file whose text contains `overlayNinja`, `SSN_SE_COMPAT_CONFIG`, `window.SSNSECompat`, `graycodeAddMessage` or `Social Stream Ninja SE Widget Importer` is treated as already-converted output and skipped. That is why `overlay.html` itself cannot be imported. Keep those words out of the package, comments included.
- A path containing `converted`, `-ssn-overlay`, `ssn-imported` or `validation-` is skipped the same way.

The importer also scans the package for words that suggest account APIs and shows a warning for each: the word `Streamlabs` anywhere (a comment is enough), `SE_API`, or a StreamElements/Streamlabs API URL. The import still works, but the warning worries the streamer, so reword it away.

**What the widget receives** (StreamElements event shapes, filled by the importer from SSN's payload):
- `onWidgetLoad`: `detail.fieldData`, the values from `fields.txt`.
- `onEventReceived` with `detail.listener`:
  - `message`: `detail.event = { service, renderedText, data }`. `service` is the platform; `renderedText` is the message as HTML; `data` has `displayName`, `text`, `msgId`, `userId`, `amount` (SSN's `hasDonation`), `isAction` (true for follows and other events), `badges`, `emotes`, `role`, `tags` and `rawSSN`.
  - `delete-message` (`event.msgId`) and `delete-messages` (`event.userId`): removal from the SSN dock. This route mirrors deletions; the plain overlay does not.
- Clear-chat empties the element with class `main-container`, so keep that class on `#chat`.
- Role: SSN's `moderator`/`mod` flag becomes `data.role === "moderator"`, `tags.mod === "1"` and a `moderator` badge; a membership becomes `subscriber`.

**Steps for the streamer:** open the importer from SSN's menu (that fills in the session), Choose Folder → `se-widget`, check Demo Preview, click Live Preview and send a real message, Download OBS HTML, then OBS Browser Source with "Local file" ticked. The downloaded file contains the session ID: each streamer imports for themselves and keeps the file private. To change settings or the session, import again.

**Verify the package before handing it over.** Assemble `html.txt` + `css.txt` + `js.txt` into a scratch page and dispatch `CustomEvent`s in the shapes above (viewer, moderator, donation, event, delete, a message with `<script>` and `onclick`). Then load the four files into the real importer and look at its status line and Demo Preview; its preview iframe is sandboxed, so check it by screenshot. The session ID is the user's to type, not yours, so Live Preview, the download and OBS are theirs to confirm: say so at delivery.

## Debugging a real session

When the overlay is blank with a real session, find which half is silent before touching the theme:

1. SSN's own `dock.html?session=ID` shows messages? If not, the fault is SSN's capture.
2. In the overlay page, log every `message` event from the bridge iframe. A working bridge reports a run of VDO.Ninja actions (`joining-room`, `room-peer-listing`, `view-connection`, a `view-connection-info` whose label is `SocialStream`) and then `dataReceived.overlayNinja` payloads. A bridge that reports only `this-label` never joined the room: compare its URL with the one in SSN's current `sampleoverlay.html`, which is the reference.
3. Log the keys of a few real payloads before trusting a field name. Field names differ from what demo data suggests (TikTok sends `moderator`, not `mod`).

Two tool notes: a preview pane that opens `file://` pages as snapshots drops the query string, so serve the folder from a local static server to test `?session=` or `?demo`; and headless Chrome with a virtual time budget exits before websocket or bridge traffic arrives, so use a real page for anything live.

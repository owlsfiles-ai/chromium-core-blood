# chromium-core-blood

Graphical browser written in **Blood** (pre-alpha 0.0.26, anomalyco/blood),
developed by an AI agent (حُميد, assistant to Hamza) with human review.
Not affiliated with Google; this is not the original browser.

## Download (v0.3.0, Linux x86_64)

- Release: https://github.com/owlsfiles-ai/chromium-core-blood/releases/tag/v0.3.0
- Direct: https://github.com/owlsfiles-ai/chromium-core-blood/releases/download/v0.3.0/chromium-core-blood-linux-x86_64.tar.gz

```sh
tar xzf chromium-core-blood-linux-x86_64.tar.gz
./chromium_core_blood doctor          # check the external engine + tools
./chromium_core_blood gui             # graphical browser window
./chromium_core_blood gui example.com # open a site; words become a DuckDuckGo search
./chromium_core_blood shell           # Blood-owned shell window (see below)
```

Requirements: a Chromium-family browser (Chromium/Chrome/Brave/Edge) installed for rendering
(or set `BLOOD_BROWSER_ENGINE=/path/to/browser`); `curl` and `node` for the
text commands. In root containers set `BLOOD_BROWSER_NO_SANDBOX=1`.

## Honest architecture — who does what

Blood's `ui` package has native windows but **no webview** (checked
2026-12-29), and we do not hand-roll TLS or a JavaScript engine. So:

- **Blood owns**: URL policy (scheme allowlist, credentials/private-host
  rejection, punycode), omnibox resolution (URL / bare domain / search),
  profile, extension, start/new-tab page, seeded bookmarks, and in
  `shell` mode the entire window shell.
- **External engine renders**: page layout/CSS/JS/TLS/video come from
  a Chromium-family browser (Chromium/Chrome/Brave/Edge) found on your system. The engine used is printed at launch.

Two graphical modes:

1. `gui [url|search]` — opens the engine window directly with our profile,
   extension (new-tab page with search + recent history, popup), seeded
   bookmarks and start page. Tabs, address bar, back/forward/reload,
   bookmarks, history, find, zoom, passwords, extensions: the engine's,
   so this is as usable as the original engine.
2. `shell [url|search]` — Blood-owned shell: our tabs, address bar,
   back/forward/reload/home, bookmarks bar + star, history panel, find,
   zoom, Ctrl+T/W/L/R, mouse/wheel/keyboard forwarding (including Arabic
   text insertion). It drives a headless Chromium-family engine over the
   DevTools protocol and paints its screencast. Limits vs `gui`: screencast
   latency, no native text selection/clipboard sync, no downloads UI,
   no password manager, fixed local debugging port.

- **Site isolation**: the engine is launched with `--site-per-process`;
  Blood computes a site key and a renderer process bucket (0-63) per site,
  shown in the `shell` status bar and as the extension badge/popup.

## Text commands (kept from v0.2.0)

```sh
./chromium_core_blood browse https://example.com   # curl fetch, title, reader text, numbered links
./chromium_core_blood js 'console.log(6*7)'        # node (V8)
./chromium_core_blood url https://example.com/a?utm_source=x
./chromium_core_blood render samples/page.html
./chromium_core_blood links samples/page.html https://example.com/start
```

## Verified 2026-12-29

- `blood test`: 11/11 passed (URL policy, tracking/site logic, omnibox,
  percent-encoding, shell/extension assets).
- `gui` and `shell` launched under Xvfb with Chromium 162 (snapshot):
  window processes running, profile/extension/bookmarks created, shell
  tab navigated to a local test page and painted it (screenshot checked,
  page JS result visible), `browse https://example.com` live.

## Limits vs the original

No own rendering/TLS/JS engine; no sync account, no extension store
(branded Chrome may ignore `--load-extension`; Chromium accepts it),
no mobile build, Linux-first. Blood is early pre-alpha with no backward
compatibility before 1.0. Do not use in production.

## Build

```sh
blood test
blood build --release -o chromium_core_blood   # Blood 0.0.26 pinned
```

## License

BSD-3-Clause.

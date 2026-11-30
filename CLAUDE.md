# CLAUDE.md — scratch_helper

## What this project is
A tiny, zero-dependency local web app that teaches **Scratch 3.0** (offline desktop
editor) to a young child. It talks to **any Ollama-hosted model** (default
`glm-5.2:cloud`) via the OpenAI-compatible `/v1/chat/completions` endpoint — either
through the local Ollama desktop app or directly to the Ollama Cloud API with a key.
The browser sends questions to a small Node proxy; the model answers in English or
Bulgarian, explains the steps on the left, and draws the actual Scratch blocks on the
right with scratchblocks.

## Regulatory & data posture
This is a **personal, open-source (MIT), non-commercial, local-first** project and
a **work in progress**. These properties are load-bearing for its regulatory
posture (EU AI Act Art 2(12) open-source exemption; Art 3(10) "commercial
activity" gate on "making available on the market") — preserve them:
- **No training, no retention by the app.** The Node process runs on the user's
  machine; the only network egress is to the Ollama backend the deployer
  configured. The author runs no hosted service and sees/stores no data.
- **Local model is the recommended setup**, especially for a child — with a
  purely local model nothing leaves the machine. `gemma4:e4b` is the suggested
  default for a typical laptop/home PC; `gemma3:4b` / `gemma3n:e4b` are lighter.
- **Cloud is the deployer's choice and responsibility.** With a `:cloud` model
  conversations go to Ollama Cloud for inference; whether Ollama logs/retains
  them is the provider's policy, not this app's. The README "Disclaimer" shifts
  responsibility to the cloner/deployer (they become a deployer using it
  personally for their own children) — keep that wording.
- **User-facing AI/cloud disclaimers are surfaced in the UI** and must not be
  removed without a replacement: the welcome-screen `welcomeDisclaimer` i18n
  string ("AI can make mistakes / Scratch 3.0 only"), and the preferences-modal
  `prefsParentNote` ("ask a parent before using cloud; local keeps everything on
  this computer"). The short `subtitle` stays in the header; the long disclaimer
  lives in the welcome card (before the first chat), not the header.
This is project context, not legal advice. Keep the README's "Privacy & data" +
"Disclaimer" sections consistent with these points.

## Architecture
- `server.js` — zero-dependency Node HTTP server.
  - Serves `public/` static files (+ `/img/` from the repo-root `img/` dir).
    `index.html` is NOT streamed verbatim: the server reads `preferences.json`
    and rewrites the `#splashLogo` src to the saved language's logo
    (`logo_bg.png` / `logo_en.png`) before sending, so the loading splash shows
    the right logo on the very first paint. `app.js` boot calls
    `applyI18n("en", { syncSplash: false })` — it seeds the English UI strings
    but deliberately does NOT touch `#splashLogo` (the server already set the
    right one); only `loadPreferences()` later calls `applyI18n(prefs.lang)` with
    `syncSplash` on, which sets the SAME logo the server injected. If the boot
    call synced the splash, it would set the English default before prefs load →
    a brief English flash on a Bulgarian refresh (BG → EN → BG). Do NOT "fix"
    this by making the boot `applyI18n` sync the splash. No prefs → English.
  - Proxies `/api/chat` to Ollama at `${OLLAMA_BASE}/v1/chat/completions`, picking
    `http` vs `https` from the URL. Two backends: the local Ollama app
    (default `http://localhost:11434`, no key) or the Ollama Cloud API
    (`https://ollama.com` + `OLLAMA_API_KEY`). Auth header is `Bearer ollama`
    (a harmless placeholder the local daemon ignores) unless `OLLAMA_API_KEY` is
    set, in which case it's `Bearer <key>`.
  - Reads/writes `preferences.json` via `/api/preferences`.
  - Persists chat history in `scratch_helper.db` using built-in `node:sqlite`
    (Node 22.5+; experimental, so `start.bat`/`start.sh` pass `--no-warnings`).
  - Has a strict **topic gate** before `/api/chat`: a short, non-streaming
    classifier call refuses non-Scratch/non-robotics questions before the tutor
    ever sees them. It feeds the classifier **only the latest user message**
    (not the whole history) — see performance note below.
  - **Security hardening:** sends a strict CSP (`default-src 'self'`;
    `script-src 'self'` — scratchblocks has no `eval`/`new Function`, verified;
    `style-src 'self' 'unsafe-inline'` because scratchblocks builds SVG with
    inline styles; `connect-src 'self'`; `frame-ancestors 'none'`) plus
    `X-Content-Type-Options: nosniff`, `Referrer-Policy: no-referrer`,
    `X-Frame-Options: DENY` on every response. `decodeURIComponent` on the
    static-file path and on `/api/chats/:id` is wrapped in try/catch — a
    malformed `%`-sequence throws `URIError` (reachable via a no-cors fetch from
    any page) that would otherwise crash the process via `uncaughtException`;
    it now returns 400. Request bodies (`readBody`) and the chat accumulator
    are capped at 1 MiB (413 + `req.destroy()` on overflow). The Docker image
    runs as the non-root `node` user with a node-owned `/data` volume (see
    Dockerfile). Do NOT weaken the CSP (e.g. adding `'unsafe-inline'` to
    `script-src`) without re-verifying scratchblocks has no eval.
- `public/app.js` — streaming frontend with i18n, preferences modal, chat drawer,
  right-pane block sub-tabs (one tab per assistant answer that contains blocks),
  and a hover “↖” icon under each tab that scrolls to the matching chat message.
  The tab strip (`#blockTabs` > `#tabStrip`) is a modern overflow scroller: the
  native scrollbar is hidden, and contextual `‹`/`›` chevron arrows + edge
  gradient fades appear **only when the tabs overflow** (`scrollWidth >
  clientWidth`, JS toggles `.overflow`/`.can-left`/`.can-right`), arrows disable
  at the ends, the active tab auto-scrolls into view, and ArrowLeft/Right/Home/
  End move between tabs (WAI-ARIA roving tabindex). This handles 20+ follow-up
  answers without an ugly scrollbar — no hard "dropdown at N" threshold; the
  overflow detection itself is the threshold (a few tabs that fit stay a plain
  row, EN or BG).
  Also runs the **loading splash**: on every open/refresh a full-screen `#splash`
  overlay fades in showing the language-matching logo (`/img/logo_en.png` or
  `/img/logo_bg.png`). The correct src is injected server-side into `index.html`
  (see `server.js` above) so the first paint is already right; `applyI18n`
  re-syncs it after boot as a backstop. The splash is held for ≥1.5 s **and**
  until the boot fetches (`checkHealth` + `loadPreferences` + `refreshChatList`)
  settle — whichever is longer — then fades out and is removed from layout
  (`.hidden`).
- `public/index.html` + `styles.css` — two-pane dark Claude-style UI. The splash
  overlay (`#splash`, z-index 9999) sits above the modal (z-index 50). The chat
  history drawer already scrolls (`.drawer` is a flex column bounded by
  `top`/`bottom`; `.drawer-list` is `overflow-y:auto`) with a slim themed
  scrollbar; the block-tab strip hides its native scrollbar (see `app.js`).
- `scratchblocks-prompts/system.md` — the full bilingual tutor system prompt.
  - It is prepended to every chat (plus a short per-child context from prefs).
  - Contains hard safety rules: only Scratch 3.0 + official Scratch extensions.
  - Tells the child **which Scratch palette** each block lives in, and where in
    the palette for ages ≤8.
- `public/vendor/scratchblocks.min.js` + `public/locales/bg.json` — block renderer.

## How to run
```bash
start.bat        # Windows
./start.sh       # Linux / macOS
```
Or manually: `node --no-warnings server.js` and open `http://127.0.0.1:8787`.

For the Ollama Cloud API instead of the local app:
```bash
OLLAMA_BASE=https://ollama.com OLLAMA_API_KEY=<key> SCRATCH_MODEL=glm-5.2 node --no-warnings server.js
```
(no `:cloud` suffix in API mode — see rule 9).

## Key technical rules
1. **Zero dependencies.** Prefer Node built-ins (`node:sqlite`, `crypto`, `http`).
   If you ever need a DB replacement, keep the same schema/endpoints.
2. **UTF-8 safety.** Always read request bodies with `Buffer.concat(chunks).toString('utf8')`;
   never `raw += chunk` — Cyrillic splits across chunks and corrupts Bulgarian input.
3. **System prompt is server-side.** `server.js` prepends it; the browser cannot change it.
   Per-child prefs (age/name/gender) are injected into a fresh system prompt on every request.
4. **Safety is two-layer.**
   - Server gate in `handleChat` (`CLASSIFIER_PROMPT`) short-circuits off-topic input
     with a canned refusal SSE message. The classifier sees **only the latest user
     message**, not the conversation history. This is safe only because the gate is
     lenient (`UNSURE → SCRATCH`, and it fails OPEN on error/timeout) **and** the
     tutor prompt is the independent second layer. Do not "fix" this by re-sending
     the whole history — it adds a large cloud round-trip on every turn. Also do
     NOT lower the classifier's `max_tokens` (2048): verified live against
     reasoning `:cloud` models (glm-5.2/5.3-flash), which emit ~200-250
     reasoning tokens BEFORE the one-word verdict — small budgets truncate
     mid-reasoning (`finish_reason: length`, empty content) and the gate then
     silently fails open on EVERY message.
   - Tutor prompt (`# Scope and safety`) refuses anything that slips through.
   Be very cautious about weakening either layer — children and parents use this app.
5. **Blocks only from official Scratch 3.0 + extensions.** Allowed extensions:
   WeDo 2.0, Pen, Music, micro:bit, EV3, BOOST, Makey Makey, Go Direct.
   Extension blocks MUST end with `:: <category>` (`wedo`, `pen`, `music`, `microbit`,
   `ev3`, `boost`, `makeymakey`, `gdxfor`). Reporters put `::` *inside* parens:
   `(distance:: wedo)`. Booleans put `::` *inside* `<>`: `<tilted [any v]?:: wedo>`.
6. **Client-driven persistence.** The browser saves user/assistant messages to SQLite
   after the stream completes; history is sent back as context on the next turn.
6b. **Build help (approved-source gather) — parent opt-in, OFF by default.**
   The classifier (`CLASSIFIER_PROMPT`) has a third verdict `BUILD` for
   official/fan build questions about the allowed kits. When it fires AND
   `preferences.json` has `buildHelp: true` (a checkbox `#pBuildHelp` in the
   prefs modal, field `buildHelp` in `sanitizePrefs`), `fetchBuildContext`
   (server.js) gathers snippet-level context and injects it as a SECOND system
   message into the tutor call. Hard rules — do not weaken:
   - **Hard domain allowlist** (`education.lego.com`, `scratch.mit.edu`,
     `scratch-wiki.info`; `SCRATCH_BUILD_SOURCES` env override). Path A (key
     set): POST `https://ollama.com/api/web_search` (fixed cloud endpoint, docs
     shape `{query, max_results}` → `{results:[{title,url,content}]}`), results
     filtered to the allowlist. Path B (no key): one fixed allowlisted page —
     the Scratch Wiki WeDo 2.0 extension page (`en.scratch-wiki.info`, chosen
     because it is server-rendered; education.lego.com is a JS-only SPA for
     raw GETs). No URL from chat text or a model is ever fetched.
   - **Fail-open, always**: 10 s timeout, snippet-only (`~6 KB` cap, max 3
     snippets), nothing cached to disk (in-memory `buildCache`, 30 min TTL,
     max 20 entries, successes only) — on any failure the tutor answers from
     its own knowledge. The gather runs inside the client's existing
     "Thinking…" window; no new spinner.
   - Nothing personal rides the search path: the query is built only from the
     child's build-topic message text (never name/age/gender/history), with the
     kit name appended when none is present (e.g. a kitless "build a samurai
     robot" query gets ` WeDo 2.0`). When context is successfully gathered,
     the SERVER INJECTS the research note itself (`RESEARCH_NOTE`): a first
     SSE `content` frame ("🔎 I did a quick web check of the official LEGO
     Education and Scratch sources..." in the child's language via
     `detectLang`) written in `streamAnswer` BEFORE piping the model stream —
     deterministic across models (glm/gpt-oss differ in engagement, some
     refuse physical builds outright), and never a false claim (the note is
     only written when the fetch succeeded). The injected build-context
     header then requires an HONEST coverage statement right after the note
     ("sources don't have this exact build...") and forbids naming a source
     for content not taken from it.
     This is the app's second egress category — keep README "Privacy & data" +
     "Disclaimer" and the prefs `prefsParentNote`/`prefsBuildHelpHint` strings
     consistent when touching it.
   - **Search phase framing**: for a buildHelp-gathered answer the SSE opens
     BEFORE the gather with a marker frame `{delta:{search:true}}`
     (`startSearchPhase`, server.js), switching the client's Thinking
     indicator to `statusThinkingSearch` ("Thinking and doing online search…"
     / BG "Мисля и правя онлайн справка…"); when the gather yields nothing the
     server sends `{delta:{search:false}}` so the label cannot linger. The
     research-note content frame is then withheld until the model's FIRST
     content delta (`streamWithNotePrefix`) — the whole gather + reasoning
     window shows as Thinking, with no response visible before. The
     Thinking indicator is rebuilt ONLY when the phase label changes or the
     element is missing (updateLive guard uses `data-search`) — never per
     delta: per-delta innerHTML rebuilds restart the CSS animation and make
     the dots flicker.
   - @mock tests can't execute this server-side path (they intercept
     `/api/chat` at the browser boundary, so the server never runs) — the
     toggle round-trip + UX paths are pinned by `buildSearch.spec.js`, the
     full pipeline by `real/buildHelpReal.spec.js` (gated on a key) plus a
     live manual check.
7. **Right pane tabs.** Each assistant answer that contains a fenced `scratchblocks`
   block becomes a tab; multiple `---` scripts within one answer stack inside that tab.
   A hover “↖” icon jumps to the matching instruction message in the chat. With many
   follow-ups the tab strip becomes a contextual-arrow overflow scroller (hidden
   native scrollbar, `‹`/`›` + edge fades on overflow, keyboard Arrow/Home/End) —
   see `app.js` / `.block-tabs`. Do not "fix" overflow by wrapping tabs to a second
   row or by adding a hard dropdown threshold; the overflow detection is the threshold.
8. **Loaded chats scroll to the bottom of the last message** so the latest turn is
   always visible.
9. **Backend/model is configurable; any Ollama model works.** `OLLAMA_BASE`,
   `OLLAMA_API_KEY`, and `SCRATCH_MODEL` env vars drive it. `server.js` picks
   `http`/`https` from `OLLAMA_BASE` (so `https://ollama.com` works) and sends
   `Authorization: Bearer <OLLAMA_API_KEY>` when a key is set, else a harmless
   `Bearer ollama` placeholder the local daemon ignores. `checkHealth`
   short-circuits for the cloud API (`/ollama\.com/`) — `/api/tags` needs auth
   the local probe doesn't send, and cloud has no "installed models" notion.
   **`:cloud` suffix rule:** the suffix (e.g. `glm-5.2:cloud`) is a *local-app
   routing signal* only — the local daemon strips it before proxying to Ollama
   Cloud. When `OLLAMA_BASE=https://ollama.com` (direct API), use the **plain**
   model name (`glm-5.2`); the server prints a warning if it sees `:cloud` there.
   A gitignored `.env` next to `server.js` is loaded at startup (`loadEnvFile`)
   so you can set these without shell exports; real env vars still override it.

## File structure
```
server.js                       Node proxy + SQLite + prefs + safety gate
public/
  index.html                    App shell + prefs modal + chat drawer
  app.js                        Frontend state, i18n, SSE streaming, tabs
  styles.css                    UI styles
  vendor/scratchblocks.min.js   Block renderer (v3.7.0 UMD)
  locales/bg.json               Bulgarian block locale
scratchblocks-prompts/system.md Tutor system prompt (bilingual + safety)
start.bat / start.sh            Launchers
playwright.config.js            Playwright config (webServer, reporters, projects)
tests/
  pages/                        page objects (Base/Chat/BlocksPane/Preferences/ChatHistory). ChatPage.chatsBtn is the data-i18n="chats" language probe used by languageChange.spec.
  support/                      mockOllama (route interception: mockChatAnswer / mockChatSequence / mockChatEmpty / mockChatDrop / mockChatPartialThenHold / mockOllamaHealthCheck), sqliteFactory, env, globalSetup (seeds DB once)
  utils/testConstants.js        shared seed chats (FULL/MEOW) + follow-up answers/questions + 20-tab builder + OFFTOPIC_QUESTION
  specs/initial.spec.js         @mock initial smoke test (first-run modal; deletes preferences.json in beforeEach) + first-run-modal-cannot-be-dismissed-until-saved guard + age-input (cap 17 / filter non-digits / reject empty)
  specs/newChatAndDeleteChat.spec.js @mock new-chat + delete-chat (delete is self-contained) + new-chat-mid-stream abort (held mock -> Start new chat -> welcome, 0 tabs, composer re-enabled)
  specs/gender.spec.js          @mock gender preference round-trip
  specs/followupBlocks.spec.js  @mock follow-up -> 2nd block tab + ↖ jump-to-message (fresh + seeded chat); 20-tab arrow-scroll test; tab-strip keyboard nav (Arrow/Home/End roving tabindex)
  specs/splashLogo.spec.js      @mock served index.html splash logo matches saved language (no EN flash on BG refresh)
  specs/ollamaConnectionErrors.spec.js @mock /api/health error branches (Ollama down / model missing / fetch fail) -> UI reacts (dot + composer enable/disable); OK state NOT mocked; + chat-drops-mid-thinking (health stays green, chat shows error) + chat HTTP-error (502 -> ollamaFail, composer re-enabled)
  specs/stopButton.spec.js      @mock Stop button aborts the stream -> "(stopped)" marker + composer re-enabled (health stays green); + Stop-with-partial-content (mockChatPartialThenHold: prose kept, (stopped), partial fence -> 1 tab, no connLost)
  specs/emptyAnswers.spec.js    @mock empty/no-blocks finalize paths: no content -> noAnswer2; reasoning-only -> noAnswer; prose-no-fence -> no tab + blocksEmpty
  specs/persistence.spec.js     @mock mocked answer persists across reload; reload -> drawer -> open by title -> assistant msg + tab rebuilt from DB
  specs/languageChange.spec.js  @mock language switching via prefs modal (EN "Chats" -> BG "Чатове" -> reload persists -> back to EN); deletes preferences.json in beforeEach for a deterministic EN start
  specs/buildSearch.spec.js     @mock buildHelp toggle round-trip (default OFF) + official-build question answers/tabs identically with toggle on/off (UI contract; server gather can't run under browser-boundary mocking)
  real/buildHelpReal.spec.js    @real x2 (gated on key; API-monitored — asserts the assistant persistence POST body before the UI): (1) buildHelp on -> note + fenced program + rendered SVGs + child addressed by name; (2) checkbox removed -> new chat via example chip answers WITHOUT the note
  real/safety.spec.js           @real safety-gate test (off-topic -> refusal; gated on key)
Dockerfile                      app image (zero-dep, node:22-slim, non-root USER node, /data volume owned by node)
docker-compose.yml              scratch-app + official Playwright container (shared DB + preferences volume; `expose`, no host port)
.github/workflows/playwright.yml CI: lint job + 2 test jobs (mock always, real gated on OLLAMA_API_KEY via check-secret; isolated compose projects; workers=1 serial; concurrency cancels superseded runs; reporter guarded + continue-on-error)
scripts/test.sh / test.bat      no-Docker local test run
.github/workflows/playwright.yml  CI: lint + mock/real Playwright shards
.github/workflows/claude-ollama.yml  AI PR review + @claude assistant (claude-code-action on Ollama Cloud)
scripts/lint.js                 zero-dep lint (`node --check` syntax pass + warning pass: eval/new Function, loose ==/!=; + package.json no-`dependencies` invariant + git local-data guard; `npm run lint`, runs in CI before tests)
```

## Git / local data
- `.gitignore` already excludes:
  - `preferences.json`
  - `scratch_helper.db*` (SQLite DB + WAL/journal)
  - `.claude/`
  - planning scratch files (`PLAN.md`, `TODO.md`, etc.)
  - `package-lock.json` — local-only, deliberately NOT committed. The app is
    zero-dependency (end users never `npm install`), `@playwright/test` is
    pinned exactly in `package.json`, and CI/Docker install with
    `--no-package-lock` and regenerate the tree anyway; a committed lock would
    also carry macOS-only `fsevents` entries that clash with the Linux CI image.
    Use `npm install`, never `npm ci` (which requires a lock). Revisit if a
    runtime dependency is ever added.
- Never commit local user data. After testing, reset state with:
  `rm -f preferences.json scratch_helper.db scratch_helper.db-*`

## Common gotchas
- **Loading splash covers the UI for ≥1.5 s on every open/refresh.** `#splash`
  (z-index 9999) fades in immediately and is only removed (`display:none` via the
  `.hidden` class) once `Promise.all([bootReady, 1.5s])` settles, where `bootReady`
  is `Promise.allSettled([checkHealth(), loadPreferences(), refreshChatList()])`.
  Because `checkHealth` short-circuits for the cloud API, `bootReady` is fast and
  the 1.5 s minimum dominates — but in **local-app mode** a slow `/api/tags` probe
  holds the splash longer (that is intended: it masks the real boot cost). The
  splash sits above the first-run prefs modal, so the modal is only interactable
  after the splash clears. **Tests must wait for it** — `ChatPage.open()` already
  does (`expectSplashGone()` awaits `#splash` hidden); any spec that calls
  `page.reload()` directly must call `chat.expectSplashGone()` afterward.
- The default model (`glm-5.2:cloud`) is a **reasoning model**: it streams
  `delta.reasoning` before `delta.content`. The UI renders the "Thinking…"
  indicator **immediately on send** (before any delta) to mask the server-side
  classifier round-trip; `updateLive` replaces it once reasoning/content actually
  arrives. A non-reasoning model simply won't emit `delta.reasoning`; the UI
  still works (it falls back to a cursor while `content` is empty).
- **Cloud API is HTTPS.** `server.js` uses `pickModule(url)` to choose
  `http`/`https`; if you ever add another upstream call, route it through the
  same helper instead of hardcoded `http.request`, or cloud requests will fail
  with a TLS/protocol error. `checkHealth` deliberately skips `/api/tags` for
  cloud because that endpoint requires auth and cloud has no "pulled models"
  list — don't "fix" it by probing `/api/tags` against `ollama.com`.
- **Pre-thinking latency is the topic gate.** Before the tutor stream can start,
  `handleChat` blocks on one non-streaming cloud round-trip to classify the latest
  user message. That call is the dominant cost before the first token — which is why
  it now takes only the latest message and the UI shows the thinking spinner up front
  rather than waiting for the first delta.
- scratchblocks uses the **input language** as the display language. The model must
  emit blocks in the same language the child asked in (`en` or `bg`).
- Ollama blocks cross-origin browser requests; that is why the same-origin Node proxy
  exists. Do not try to call Ollama directly from `app.js`.
- Port fallback: `server.js` tries 8787, 8788, 8789, 8790 — unless `PORT` is set,
  in which case it binds only that port. `HOST` (default `127.0.0.1`),
  `SCRATCH_DB_PATH` (default `scratch_helper.db` next to `server.js`), and
  `SCRATCH_PREFS_PATH` (default `preferences.json` next to `server.js`) are also
  env-configurable, mainly for the Docker test setup (bind `0.0.0.0`, share a DB
  **and preferences** volume with the SQLite test factory). `SCRATCH_NO_OPEN=1`
  skips the desktop browser launch (headless/CI/Docker). `initDB` sets
  `PRAGMA journal_mode=WAL` + `busy_timeout=5000` so the test factory can
  read/write the same DB file concurrently with the server.
- **Docker compose service is named `scratch-app`, NOT `app`.** The DNS hostname
  the Playwright browser navigates to must not be `app`: the bare hostname `app`
  matches Google's HSTS-preloaded `.app` gTLD (force-https, includeSubDomains),
  so Chromium force-upgrades `http://app:8787` → `https://app:8787` and fails
  with `net::ERR_SSL_PROTOCOL_ERROR` (the app is plain HTTP). A hyphenated name
  avoids the preload match. Do NOT rename it back to `app` (also avoid `dev`,
  `page`, `foo`, `google`, `play`, `youtube`, ...).
- **`preferences.json` must be shared across the app and tests containers.** In
  Docker, `SCRATCH_PREFS_PATH=/data/preferences.json` is set on BOTH the
  `scratch-app` and `tests` services (the `dbdata` volume is mounted in both), so
  a spec's `fs.unlinkSync(prefsPath())` resets the file the app actually reads.
  Without this, the app reads its own unmounted `/app/preferences.json`, the
  unlink is a no-op, and `initial`/`gender`/`splashLogo` fail in CI (they pass
  locally because there the repo-root file is the app's file).

## Functional tests (Playwright)
- Playwright is a **dev-only** dependency (`@playwright/test` 1.61.1 in
  `package.json`); the app stays zero-dependency and normal users never run
  `npm install`. The Docker test image is the official
  `mcr.microsoft.com/playwright:v1.61.1` — keep its tag in sync with the npm
  version or browsers won't match.
- Two test groups, selected by tag in the test title:
  - **`@mock`** — `page.route('**/api/chat', fulfill)` short-circuits at the
    browser→server boundary, so the server classifier + Ollama call **never
    run**. Deterministic, free, no secret. The **OK / connected** health state is
    NOT mocked: the initial smoke test calls `expectOllamaConnected()` against the
    real `/api/health`, so "Ollama connected" is still verified (green in cloud
    mode whenever a key — even the `mock-dummy-key` default — is set). The
    **error** health states ARE mocked — in `ollamaConnectionErrors.spec.js`,
    `mockOllamaHealthCheck` (and `route.abort('failed')` for the fetch-failure
    branch) drive the UI's `checkHealth` branches that can't be reproduced
    deterministically against a real backend (Ollama down, model missing, fetch
    fail) and assert the UI reacts accordingly (red/neutral dot + composer
    enabled vs disabled). The same spec also covers a chat whose `/api/chat`
    connection **drops mid-thinking** via `mockChatDrop` (hold → `route.abort`):
    health is NOT mocked there, so the dot stays green while the chat answer
    becomes an error and the composer is re-enabled — the drop is on the chat
    path, not the health path. Principle: **don't mock the thing you're
    verifying is real** — mock only to reach error states you can't trigger
    otherwise. So the rule "do not mock `/api/health`" is scoped to the
    connected-state tests, not a blanket ban; the error-state spec is the
    deliberate exception.
  - **`@real`** — no interception; the full server→Ollama path runs. Needs a
    real `OLLAMA_API_KEY`. Used for the safety gate: Scratch question → answer +
    blocks; off-topic → neither. CI runs these only when the secret is set.
- `playwright.config.js` `webServer` auto-starts the app for no-Docker local
  runs (with the throwaway `test-data/` env — `SCRATCH_DB_PATH` /
  `SCRATCH_PREFS_PATH` — so it NEVER touches your real repo-root
  `preferences.json` / `scratch_helper.db`) and **reuses** the app container for
  Docker/CI runs (via `BASE_URL`). Locally `reuseExistingServer` is OFF: Playwright
  owns the server lifecycle and tears it down after, and a stale server on 8787
  makes the launch fail loudly instead of silently reusing it (which used to
  clobber real data over HTTP). `reuseExistingServer` is ON only in Docker/CI
  (`IS_DOCKER` = non-default `BASE_URL`), where the app runs in its own container.
  `globalSetup` (`tests/support/globalSetup.js`) clears + seeds the shared DB
  once before all tests; specs read the seed rows and must NOT call `db.clear()`
  themselves (that wipes rows out from under other specs/retries). `workers=1`
  is **required**, not just preferred — the suite is NOT parallel-safe at
  `workers>1`: `initial.spec.js` deletes `preferences.json` to force the
  first-run modal, and a concurrent spec saving prefs recreates it before the
  initial page reads `/api/preferences`, so the modal never opens (reproduced
  ~1/8 at `workers=2`). Serial execution is race-free. To raise workers later,
  first decouple `initial.spec` from the shared `preferences.json` (e.g. mock
  `/api/preferences`).
- The **SQLite factory** (`tests/support/sqliteFactory.js`) opens the same DB
  file via `node:sqlite` (WAL + busy_timeout) and can clear/reset/createNew and
  seed chats/messages. In Docker, `SCRATCH_DB_PATH` points both containers at a
  shared volume; `SCRATCH_PREFS_PATH` does the same for `preferences.json` (see
  the gotchas above). Cross-container SQLite over a shared volume is fine for the
  factory's seed/clear workload; avoid heavy concurrent writes.
- Page objects derive from `tests/pages/BasePage.js` (`loc(selector, options)`
  forwards Playwright filter options like `hasText`/`has` — dropping the 2nd
  arg silently breaks title filters, which is why `rowByTitle` filters by
  `hasText`). Add new screens as new page objects rather than driving selectors
  inline in specs. `ChatPage.open()` navigates **and** awaits the loading splash
  (`expectSplashGone()` → `#splash` hidden, 10 s timeout) before returning, so
  every spec starts with the UI interactable; any spec that calls `page.reload()`
  directly must also call `chat.expectSplashGone()` after it (the splash re-shows
  on reload). Non-initial specs call `prefs.ensureDismissed()` right after
  `chat.open()` so a missing `preferences.json` (fresh CI/Docker) doesn't block
  the test; the initial smoke test drives the modal explicitly.
- CI runs **a single `lint` job** plus **two test jobs**: `mock-tests` (always)
  and `real-api-tests` (gated on `OLLAMA_API_KEY`). The `lint` job
  (`node scripts/lint.js` — a zero-dependency `node --check` pass over every
  project JS file, built-ins only, no `npm install`) runs in parallel with
  `check-secret`, and BOTH test jobs `needs: lint` (mock-tests) /
  `needs: [check-secret, lint]` (real-api-tests), so a syntax error fails the
  whole pipeline fast and cheaply before either shard pays for a ~30-60s Docker
  build. `scripts/lint.js` is also `npm run lint` locally. (gated on
  `OLLAMA_API_KEY`). Each is its own job on its own runner with its own
  `COMPOSE_PROJECT_NAME` (`scratch-mock` / `scratch-real`) so the
  `dbdata`/`nm` volumes and `scratch-app`/`tests` containers never collide. There is
  **no internal sharding** (no `--shard` matrix) — the `@mock` suite is small,
  and sharding would multiply the per-shard Docker build + `npm install`
  overhead for ~0s of savings and leave an empty green shard; re-enable a
  `--shard k/N` matrix once `@mock` grows past ~10 tests. Each job runs serially
  (`workers: 1`, required — see above). The real job is gated through a
  `check-secret` job because a job-level `if` can read `needs.*.outputs` but
  **not** `secrets` **or `matrix`** — the secret is materialized into a job
  output (via an `env:`-mapped secret, not interpolated into the `run` script),
  then `if: ${{ needs.check-secret.outputs.has_key == 'true' }}` skips the whole
  real job when there is no key. (Triggers are `pull_request` to `main` and
  `push` to `main`, plus `workflow_dispatch` for manual runs — a feature-branch
  push only triggers YAML validation, not a run. A manual run is gated like
  every run by `check-secret` (no key → lint + mock shard only, free), and the
  concurrency group includes `event_name`, so a manual run gets its own group
  and can't cancel an in-flight PR/push run.) A `concurrency` block cancels superseded runs on the
  same ref/event. CI reports: HTML report uploaded as an artifact (one per job);
  JUnit XML → `dorny/test-reporter` posts a pass/fail summary on the run. The
  reporter step is guarded with `hashFiles('test-results/junit.xml')` and
  `continue-on-error: true`, so a missing report file or a fork PR's read-only
  token (`checks: write` denied) never fails the job — the `Run tests` step is
  the source of truth.

## AI PR review workflow (.github/workflows/claude-ollama.yml)
A second CI workflow alongside playwright.yml: an automatic code review of
every PR and an interactive @claude assistant (issue/PR comments), backed by
**anthropics/claude-code-action v1 with Ollama Cloud as the
Anthropic-compatible backend** (`ANTHROPIC_BASE_URL=https://ollama.com`).
Verified against the action's sources — keep these mechanics when touching it:
- **Env passthrough is the mechanism.** The action has NO base-url/model
  inputs; `base-action/src/parse-sdk-options.ts` copies `process.env`
  wholesale into the CLI call, so the job-level `ANTHROPIC_BASE_URL`,
  `ANTHROPIC_AUTH_TOKEN`, and model-alias vars (`ANTHROPIC_MODEL`,
  `ANTHROPIC_DEFAULT_{OPUS,SONNET,HAIKU}_MODEL`,
  `CLAUDE_CODE_SUBAGENT_MODEL`) are the supported configuration surface.
- **The key must be set twice.** The action's env validation
  (`base-action/src/validate-env.ts`) hard-fails unless `ANTHROPIC_API_KEY`
  is present — it never reads `ANTHROPIC_AUTH_TOKEN` — so the Ollama key goes
  both into the `anthropic_api_key` input (satisfies validation) and into
  `ANTHROPIC_AUTH_TOKEN` (the `Authorization: Bearer` credential the CLI
  actually sends to ollama.com, per Ollama's own Claude Code docs). Both carry
  the same key.
- **Plain model name** — a step strips a `:cloud` suffix (rule 9); model
  resolution order: `vars.CLAUDE_MODEL` → `vars.SCRATCH_MODEL` → `glm-5.2`.
  All aliases are pinned so every internal fallback resolves to a model that
  exists on Ollama. A strip step removes a `:cloud` suffix from ALL five
  model vars (main, aliases, subagent) — stripping only the main var would
  leave fallbacks sending a suffixed name to the direct API (404s) while the
  main model looks fine.
- **`track_progress: "true"` pre-creates the review comment** and streams
  session updates into it. Without it, agent mode on `pull_request` events
  completed but posted nothing (the model's comment-tool calls were denied —
  so a "successful" session had zero visible output, reproduced twice); with
  it the comment exists immediately, so the auto-review is always visibly
  delivered. It composes with `use_sticky_comment: "true"` — the progress
  comment IS the sticky comment (same thread, re-run replaces content, not
  adds a new one).
- **`allowed_bots: "github-actions[bot]"` whitelists only our own bot** for
  PR-initiated runs. The action refuses bot-initiated workflows by default
  (anti-loop guard), and commits an interactive `@claude` run pushes to a PR
  arrive as `github-actions[bot]` (the GITHUB_TOKEN identity), so that PR's
  `synchronize` review was refused until whitelisted. Keep it narrow, never
  `"*"`: bots cannot open PRs here unless the owner installs them. Bot
  *comments* need no whitelist — `GITHUB_TOKEN` events never trigger
  workflows. If runs ever switch to App-token identity, add `claude[bot]`.
- **The "uncommitted CLAUDE.md" a reviewer sees in its own checkout is the
  action's restore artifact, not maintainer state.** For `pull_request` runs
  the action force-restores CLAUDE.md (and other sensitive paths) from the
  base branch because the PR head is untrusted, so the checkout's `git
  status` shows CLAUDE.md modified even on a fully clean repo, and the diff
  can look like leftover maintainer edits (one run misjudged it as claiming
  a `workflow_dispatch` that main lacked — it didn't; the checked PR *branch
  head* predated the merge that added it). Don't treat the restore diff as
  maintainer leftovers or act on it.
- **Auto-review runs on EVERY `pull_request` event — including pure
  branch-updates.** An earlier conditional skip (first-parent walk deciding
  "merge-only push = no diff change = review-free") was deliberately REMOVED
  on 2026-11-29: it interacted badly with concurrency cancellation and
  max-turns failures (a push could remain unreviewed with nothing
  re-triggering a review). The maintainer decided re-running the review on
  branch-updates is acceptable Ollama-token cost; do not re-add a
  conditional skip without discussion. Every run is still bounded by
  `--max-turns 25` and the 30-minute job timeout.
- **The auto-review cannot push; the action is pinned by SHA.** The review
  step's `claude_args` adds `--disallowedTools 'Bash(git push:*)'` (quoted —
  verified the action's shell-quote parsing keeps the pattern intact) so a
  misfired "helpful fix" can't create pushes, each of which would trigger
  another billed review. Both steps pin `anthropics/claude-code-action` to
  the full commit `4411a9e9…` (v1.0.290) instead of the mutable `@v1` tag —
  bump manually to pick up new action releases. At every bump, re-verify
  that every `with:` key this workflow passes still exists in the new
  release's action.yml (unknown inputs fail silently); all eight keys this
  workflow passes were verified present at `4411a9e9`. `check-secret` runs
  with `permissions: {}` (it needs nothing).
- **Concurrency is split auto vs chat, and chat runs queue.** The group kind
  is `auto` for `pull_request` events and `chat` for mention/comment events,
  so an interactive `@claude` run cannot cancel an in-flight auto-review (a
  canceled review leaves its pushes unreviewed and a frozen progress
  comment). Within `auto`, superseded review runs still cancel. Within
  `chat`, cancel-in-progress is false — the workflow fires on EVERY comment
  on a thread, so unconditional cancel would kill in-flight `@claude`
  sessions on any plain reply; chat runs queue instead, and GitHub keeps
  only the newest pending run. The `pull_request` trigger is deliberately
  UNfiltered (no `branches:`) — the maintainer wants auto-reviews on PRs
  targeting ANY base branch, not just main; that is intended billing, not
  a bug.
- **Residual risk, deliberately accepted: the Ollama key lives in the review
  session's own environment.** The env passthrough (`{...process.env}`) IS
  the integration mechanism, so a prompt-injected session could read and
  exfiltrate the key; the action's env-scrubbing only applies when
  `allowed_non_write_users` is set (we don't use it). Mitigations are
  key-side: spend cap on the Ollama account, periodic rotation, never reuse
  the key across repos. Do not "fix" this by enabling
  `allowed_non_write_users: '*'` — it changes the write-gate posture
  without removing the exposure. Additionally, the interactive step holds
  **GITHUB_TOKEN in a step-level `GH_TOKEN` env** (for in-band `gh pr create`)
  — the token-value leak channel through gh/PR metadata is prompt-guarded
  only (same class); the token is per-job, repo-scoped, and masked in run logs.
- **Secret-disclosure guard on both steps.** `--append-system-prompt` on
  both `claude_args` forbids revealing any env/secret value in comments,
  files, commits, command output, or web requests (names only when
  diagnosing). This is defense against ACCIDENTAL disclosure: Actions run
  logs are already masked for `secrets:`-derived values by GitHub, so the
  uncovered channels are bot comments and committed files. A *successful*
  prompt injection can still override it — that residual is covered by the
  env-key residual-risk bullet above, not by this guard. If editing the
  string, keep it apostrophe-free (shell-quote parses `claude_args`).
- **Injection surface — who triggers vs what the model reads.** Strangers
  cannot trigger runs (the write-gate rejects before any model call — their
  comments only spawn free Actions minutes that self-reject), but they CAN
  comment on public issues/PRs, and by default the action's prompt includes
  comment text from every user (`<comments>` has no permission filter; only
  HTML-comment/invisible-char sanitization). Both steps set
  `include_comments_by_actor: "d-ang356,github-actions[bot],claude[bot]"`
  so outsider comment text never reaches Claude's context while multi-turn
  @claude threads still work. Web access is disallowed on both steps
  (`--disallowedTools 'WebFetch,WebSearch'`) — a fetched page would be the
  last untrusted-content door into the session, so it is closed (fetched
  content also could carry injection). If a task genuinely needs research,
  do it maintainer-side (IDE / local session, which holds no repo secrets
  in env) or temporarily drop the two WebFetch/WebSearch flags for one run.
  Remaining accepted door: issues the maintainer assigns that someone else
  authored ("Claude still reads the body — review it first", per the
  action's security docs).
- **In-band PR creation (interactive step, being tested via an issue):**
  `--allowedTools 'Bash(gh pr create:*)' 'Bash(gh pr view:*)'` + step-level
  `GH_TOKEN: ${{ github.token }}` lets a session run `gh pr create` after
  pushing (body ends with `Closes #N`; single --append-system-prompt also
  carries the PR RULE: reuse the existing PR for follow-up turns on the same
  issue, never create one for a PR-context trigger). NOT deterministic —
  model compliance per session; failures degrade to the compare-link flow.
  Pattern semantics verified fail-closed (compound commands split per
  subcommand). **INVARIANT: never add Bash(gh pr review:*), Bash(gh pr
  merge:*) or gh pr edit to this step** — with the create/approve checkbox
  ON, the tool grant is the only thing keeping bot approvals impossible.
- **Secret gating reuses the check-secret job output pattern** from
  playwright.yml (a job-level `if` cannot read `secrets`) — which also makes
  fork PRs (no secrets) skip instead of fail.
- **The Claude GitHub App is optional** (github_token passed explicitly), and
  the App is recommended for identity (claude[bot]) rather than CI triggering:
  since GitHub's **2026-06-11** change, PRs created with GITHUB_TOKEN **do**
  trigger workflows — the runs start in `action_required` and need a one-time
  maintainer "Approve workflows to run" click on the PR (new bot push → new
  approval). The older claim "GITHUB_TOKEN PRs never trigger workflows" is
  outdated.
- `id-token: write` is deliberately absent (API-key auth, not OIDC/App path;
  OLLAMA_ID token-request env vars are deleted by the action anyway).
- The review prompt pins the load-bearing invariants (zero-dep, CSP + caps,
  two-layer safety gate, UTF-8 chunking, literary Bulgarian) — keep it in sync
  with those rules. The CLI also auto-loads this CLAUDE.md from the checkout.
- Concurrency is grouped per PR/issue number; job has a 30-min timeout; each
  run costs real Ollama Cloud tokens.

## Style guidelines
- Match existing code: plain ES modules in browser, CommonJS in Node, minimal comments,
  clear variable names, no TypeScript, no frameworks.
- Keep the UI child-friendly: short labels, warm tone, large tap targets.
- **Write Bulgarian in standard literary form ( книжовен български език).** All BG
  user-facing strings (STRINGS, example chips, server-injected notes/refusals),
  test names and translations must use correct, literary Bulgarian — no
  colloquialisms, dialectisms, or wrong collocations (e.g. "построим" a robot,
  not "сградим"; "Когато", not "Кога" for "when"). This applies to my own
  chat replies in Bulgarian too, not only to the code.
- Any change touching the safety model must be adversarially tested with off-topic
  prompts in both English and Bulgarian.

## Testing tips
- Use `node --check server.js` and `node --check public/app.js` for syntax.
- Use `curl -N -X POST http://127.0.0.1:8787/api/chat ...` to capture the SSE stream.
- For scratchblocks verification, use jsdom + a fake canvas `getContext` with
  `measureText` (the project previously had QA scripts under `_qa/` that were removed).
- Verify `.gitignore` by running `git status --short` and confirming no `.db`/prefs files.

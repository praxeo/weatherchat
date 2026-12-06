# WeatherChat — repo guide for Claude

A personal weather app: a single-file Cloudflare Worker that pairs an LLM
"operational meteorologist" chat with an auto-populating, NWS-grade dashboard.
**Not a product** — a labor of love for one weather-literate user who wants to
leverage LLMs against live NWS/NOAA APIs. Favor information density, correctness,
and taste over hand-holding or consumer-friendly simplification.

## The whole app is one file

Everything lives in **`index.js`** (~9.4k lines, an esbuild-bundled Worker).
There is **no `src/` and no build step to run for edits** — the `// src/index.ts`
comments are bundler artifacts; edit `index.js` directly. Rough map:

- **Lines ~1–950**: bundled `unenv`/Node polyfills. Don't touch. (These also
  clobber `globalThis.console`/`process` at import time — relevant when testing
  in Node; see Dev loop.)
- **`var INDEX_HTML = ` …**: the **entire frontend** (HTML + CSS + client JS) as
  one big template literal.
- **`index_default.fetch(request, env)`**: the Worker entry / router.
- **Route handlers**: `handleChat`, `handleGeocode`, `handleGeoSearch`,
  `handleSummary`, `handleDashboard`, `handleTropical`, `handleBasemap`,
  `handleGround`.
- **Data functions** (one per source): `getForecast`, `getHourlyForecast`,
  `getGridpointSeries`, `getCurrentObservations`, `getActiveAlerts`,
  `getAFD`/`getProduct`, SPC (`getSPCConvectiveOutlook`, `spcDay1AtPoint`,
  `getSPCActiveWatches`, `getSPCMesoscaleDiscussion(s)`, `getSPCFireWeatherOutlook`,
  `getSPCDay48Outlook`), `getAirQuality`, `getRiverGauges`, `getNHCTropical`,
  `getMetarTaf`, `getStormReports`, `getAstronomy`, `getDroughtMonitor`,
  `getCPCOutlook`, `getWPCQPF`, `getStormEnvironment` / `getStormCells`
  (see "Storm environment and cell trends"). Tropical: `getTropicalStorms` /
  `nhcStormDetail` (NHC GIS geometry + point-relative facts), which
  `getNHCTropical` (chat tool + discussion) and `handleTropical` share.
- **`TOOLS` + `executeToolCall`**: the tool schema and dispatcher for the chat
  agent. **`buildSystemPrompt`**: the meteorologist persona.

Routes: `/` and `/index.html` (the app), `/api/chat`, `/api/geocode`,
`/api/geosearch`, `/api/summary`, `/api/dashboard`, `/api/tropical`,
`/api/basemap`, `/api/ground`, `/api/health`,
`/api/transcribe` (ElevenLabs STT) and `/api/tts` (ElevenLabs TTS) — the
voice features ported from ha-mcp-gateway.

## ⚠️ #1 gotcha: the client code lives inside a template literal

All client JS/CSS/HTML is inside `` var INDEX_HTML = `…` ``. When editing
**client-side** code:

- **Backslash escapes are eaten by the outer literal.** A regex `/\d+/` or a
  string `"\n"` in client code must be written `/\\d+/` and `"\\n"` in source. A
  lone `\n` becomes a real newline → broken script. (Prefer string methods over
  regex to avoid this.)
- **No raw backtick and no `${`** in client code — use string concatenation, not
  nested template literals.
- **Build DOM with `document.createElement` + `.textContent`**, never `innerHTML`
  on upstream NWS text (escaping + XSS). The only `innerHTML` is static, numeric
  SVG.
- **`node --check index.js` does NOT validate the client script** (it's just a
  string to Node). To catch client bugs, extract the served `<script>` and check
  that (see Dev loop).
- **`renderMarkdown` runs on every streamed paint**, so it sees half-written
  text: a table header with no separator yet, a bare `## `. Every branch of
  its line loop must consume at least one line — a branch that declines a line
  without advancing `i` is an infinite loop that freezes the tab ("Page
  Unresponsive"). The paragraph fallback guarantees this; keep it.

Backend code (handlers, data functions) is normal JS — these rules only apply
inside `INDEX_HTML`.

## NWS data specifics that bite

- Flow: `api.weather.gov/points/{lat},{lon}` → `properties.forecast` (12-hr day/
  night periods), `.forecastHourly`, `.forecastGridData` (raw grid),
  `.observationStations`.
- **`forecastGridData` is the richest source** (drives the meteogram): temperature,
  dewpoint, apparentTemperature, probabilityOfPrecipitation, skyCover, windSpeed,
  windGust, windDirection, relativeHumidity, quantitativePrecipitation. Values are
  `{ validTime: "ISO8601/PTnH", value }` — a start + ISO duration. `gridSeriesToHourly`
  expands them onto an hourly grid.
- **Units**: grid temps are °C, wind km/h, QPF mm — convert (`c2f`, `kmh2mph`, `mm2in`).
- **`quantitativePrecipitation` is an ACCUMULATION per interval** (a 6-hour block
  is the 6-hour total). Never replicate the block into each hour and sum — that
  overcounts ~6×. Prorate by window overlap (`accumOverWindow`) for totals, or
  divide across the block's hours (`gridAccumHourly`) for an hourly rate.
- NWS requires a real **User-Agent** (`env.NWS_USER_AGENT`).
- `forecast` day/night periods alternate; pair a daytime period (high) with the
  following night (low). A leading night (evening load) is a low-only "Tonight" row.
- **SPC outlook layers** (`day{N}otlk_{cat,torn,wind,hail,prob}.lyr.geojson`)
  are sampled at the point by `findHighestRiskAtPoint` / `spcLayersAtPoint`:
  - Probability areas are labelled as fractions (`"0.30"` = 30%); older
    outlooks used `"30"`. Both are handled. Before 2026-12 the app printed
    "0.30%".
  - The intensity overlay rides in the same layer: conditional intensity
    groups `CIG1`–`CIG3` now, hatched `SIGN` areas (or a `#` label) before.
    It's reported as `conditional_intensity` / `significant`.
  - **A layer whose fetch failed is `unavailable`, never "none".** Categorical
    gets `rank: null`, which keeps the dashboard tile hidden and every
    `rank >= n` check false. The chat tool adds `unavailable_layers`, and the
    discussion packet lists them under UNAVAILABLE. An outage once read to
    the model as "no risk" on a Slight-risk day.

## The dashboard

`GET /api/dashboard?lat=&lon=` aggregates everything server-side via
`Promise.allSettled` (partial-failure tolerant), edge-cached ~10 min. Returns
`{ location, current, hourly, hourlySeries, precipOutlook, daily, alerts,
astronomy, airQuality, severe }`. `hourlySeries` holds the parallel gridpoint
arrays the meteogram plots.

Client: `refreshDashboard()` fetches it; `renderDashboard()` builds the DOM.
Builders: `buildAlerts`, `buildHero`, `buildMeteogram`/
`drawMeteogram` (4-panel NWS-style meteogram: temp / precip / wind / sky, shared
time axis, synced hover crosshair, 24-48-72h toggle), `buildDaily` (dense 7-day
**table**, no bars), `buildModules` (tiles).

- The dashboard renders inside `#empty` (the home screen) and auto-tears-down when
  a chat starts, because `renderMessages()` only re-attaches `#empty` when a thread
  has zero messages. Mutate the existing nodes; don't recreate the container.
- **Refresh seam**: `refreshSummary()` also calls `refreshDashboard()`, so every
  location switch / edit / home render refreshes both. A location-keyed skeleton
  (`dashRenderedKey`) prevents showing one location's data under another's name.

## Tropical storm map

`GET /api/tropical?lat=&lon=` → `{ point, storms[], error }`, edge-cached 5 min.
`CurrentStorms.json` lists active storms; each one's geometry comes from NHC's
GIS MapServer (`NHC_GIS`), where every storm sits in a fixed slot named by its
`binNumber` (`AT4`, `EP2`, …) with one layer per product — looked up **by
name** (`nhcLayerIds`), never by hardcoded id. Per storm: forecast points
(`validtime` "DD/HHMM" UTC → `nhcValidTime`), cone, watch/warning coastline
segments (`HWR`/`HWA`/`TWR`/`TWA`), past points, advisory wind field
(34/50/64 kt) and earliest-reasonable TS-wind arrival contours, all
Douglas-Peucker simplified. Slots get reused, so features are filtered to the
storm's number. Point-relative: distance/bearing now, `inCone`
(`pointInGeometry`), and `closestApproach` (track legs interpolated for time
and wind). Each layer is optional — a slow one drops off the map, not the storm.

`GET /api/basemap` is static (week-long cache): Natural Earth 1:50m land, lakes,
borders and US/Canada state lines clipped to 180°W–5°W / 5°S–62°N, stored in
`BASEMAP_ENC` as Google-polyline strings at 0.02°, plus `MAP_CITIES` labels.
Regenerate it offline (clip → simplify ~0.03° → encode) rather than hand-editing.

Client: `fetchTropical` / `fetchBasemap`, `drawTropMap` (inline-SVG Mercator:
land, cone, warnings, wind field, past + forecast track with D/S/H/M markers,
the user's point and a leader to the closest approach, collision-checked
labels), `tropicalCard` (tabs, stats, "inside the cone" callout, layer toggles,
legend, forecast table, NHC links). `placeTropical` puts the card right under
the hero when a storm threatens the location (in cone or closest approach
≤300 mi), else after the tiles. Chat replies whose trace includes
`get_nhc_tropical` get the same card (`chatTropSlot`, cached per message;
only for replies from the last 12 h — older text would sit over today's map).

## Around you: stations, storm reports, local meteorologists

`GET /api/ground?lat=&lon=` (edge-cached 5 min) bundles three ground-truth
sources, each also a chat tool and (first two) a discussion-packet section:

- **`areaObservations`** → `get_area_observations`: IEM current observations
  for the point's WFO (`api/1/currents.json?wfo=`; one call, ~300 KB — every
  ASOS/AWOS, mesonet, co-op and DCP gauge), filtered to a radius and the last
  2 h, with a summary (T/Td/altimeter spread, peak gust, wettest gauges). Use
  altimeter, not MSLP, across stations (MSLP reductions are inconsistent).
- **`localStormReports`** → `get_local_storm_reports`: NWS LSRs from IEM's
  `geojson/lsr.geojson` by bounding box + `hours` (the legacy `lsr.php`
  ignores `wfos`), then a true radius. `automated` marks instrument sources.
  NWS-vetted social-media reports arrive here with source "Social Media".
- **`localExperts`** → `get_local_experts`: local broadcast meteorologists'
  X timelines (`X_HANDLES`, default `spann`), via `X_BEARER_TOKEN`
  (pay-per-use, $0.005/post read, each post billed once per UTC day however
  often it's re-read — so following a timeline costs about one charge per new
  post). X only, by request: no Bluesky. Scraping x.com and the free
  mirrors/embeds don't work (login, ToS, rate limits), so don't build on them.
  Post text is NFKC-normalized (people post in "bold" Unicode letters).
  **X is gated on activity** (`wxActiveAtPoint`): read — for the dashboard
  and the chat tool — only when the point has an NWS alert, SPC Day 1 ≥ MRGL,
  a tropical threat (in cone / closest approach ≤300 mi), or a non-automated
  LSR within 75 mi in 6 h; a quiet day reads nothing and the section stays
  hidden. The chat tool's `include_x` overrides it when the user asks, and
  its raw posts pass a keyword filter (`wxPostScore` ≥ 2) that drops promos
  and personal posts (`droppedNonWeather`).
- **`expertSignals`**: the dashboard never shows posts. The model
  (`SIGNALS_SYS`, low effort) distills the last 12 h of posts into flagged
  one-liners — damage, tornado, flooding, hail, power, warning, official
  orders — each `{kind, headline, place, time, url}` linking to its post;
  forecasts, promos and chatter are dropped. Cached by the post set
  (`wx-signals.internal`), so the model runs only when new posts arrive;
  `keywordSignals` is the fallback.

Client: `fetchGround` / `buildGround` / `placeGround` — the card sits under
the hero while something is happening nearby (a non-automated LSR in the last
6 h, or a damage/tornado/flooding flag in the last 3 h), above the storm card
if both are up top; otherwise after the tiles. The chat system prompt carries a **Synthesis**
method (readings and obs-vs-forecast departures first, then most likely /
reasonable worst case / non-event with the signals that tip it, provenance
rules for reports and broadcaster posts) — keep it when editing the prompt.

## Storm environment and cell trends (chat tools)

Two chat-only tools, built so the model can answer "will these storms
strengthen?" from data rather than vibes. They live in the `// src/storm.ts`
block just above `TOOLS`. Neither feeds the dashboard or the discussion packet.

- **`stormEnvironment`** → `get_storm_environment`: model forecast soundings
  from IEM's BUFKIT API (`api/1/nws/bufkit.json?lat=&lon=&model=&fall=1`;
  it 422s on any undocumented param), nearest BUFKIT site, native levels.
  HRRR → RAP by default (HRRR BUFKIT ends at f18); over 15 h it switches to
  NAM4KM → NAM → GFS. Hourly to 12 h, then 3-hourly, capped at 48 h. The
  parameters are **computed here**, not taken from BUFKIT's own fields:
  - Parcels are virtual-temperature corrected, with Bolton LCL and a
    pseudo-adiabat (RK2, 5 hPa steps).
  - ML parcel = mean θ and w over the lowest 100 hPa. MU parcel = max θe in
    the lowest 300 hPa. CIN is null when there's no LFC.
  - Effective inflow layer: CAPE ≥ 100 J/kg and CIN ≥ −250 J/kg.
  - Bunkers motion uses a non-pressure-weighted 0–6 km mean, so it differs
    from MetPy's. SRH is a discrete sum.
  - Effective STP is 0 when the effective base is elevated. SCP includes its
    CIN term. SHERBS3/SHERBE follow Sherburn & Parker 2014.
  - Also: DCAPE, PWAT, freezing level and WBZ, and both lapse rates.

  Validated against MetPy on the same profiles:
  - SRH: exact match given the same storm motion.
  - SB CAPE: about 5% above MetPy's, from the virtual-temperature correction.
  - ML parcel: within 0.01 °C.
  - PWAT: within 0.5 mm.

  BUFKIT's own `HLCY` drifts from a recomputed SRH. That is the model's field,
  so don't "fix" the code to match it.
- **`stormCells`** → `get_storm_cells`: the WSR-88D storm attribute table
  (SCIT/HDA/MDA/TVS). It comes from IEM's archive CSV
  (`cgi-bin/request/gis/nexrad_storm_attrs.py`) for the point's own radar
  (`/points` → `radarStation`, leading K/P/T dropped).
  - If the CSV comes back empty, it falls back to the all-radar current
    `geojson/nexrad_attr.geojson`. Cells within 6 mi are deduplicated, keeping
    the closer radar.
  - Field conventions: `DRCT` is the "from" direction, speed is in knots,
    range in km, heights in kft.
  - Cells are tracked by radar:id. A track breaks on a gap over 15 min or a
    jump larger than the cell's motion allows.
  - A cell counts as active only if it appears in the newest scan.
  - `cellTrend` compares two-scan means about 15 min apart: VIL, max dBZ and
    its height, echo top, POSH and max hail size, meso rank, TVS. It labels
    the cell strengthening / weakening / steady / mixed and lists the signals
    behind the label.
  - `cellGeometry` gives distance and direction now, plus the closest
    approach along the cell's motion.
  - `nearbyConvectiveWarnings` pulls active SVR/TOR warnings with their impact
    tags. It walks each warning's `references` chain to show how the tags
    changed (e.g. RADAR INDICATED → OBSERVED). Each warning is matched to the
    cell its `eventMotionDescription` points at, projected to the scan time.
  - IEM lags the radar by about 7–9 min. The output states the scan times.

The system prompt routes intensity and setup questions to these tools. It has
an **Intensity** method:
1. Trend first.
2. The environment the cell is moving into, at its ETA.
3. Mode and interference.
4. An arrival rule: times come only from a cell's closest approach, a
   warning's motion, or the hourly forecast/AFD, never from when model
   parameters peak. An earlier run on Ember-1 invented "the line behind them"
   arriving at the HRRR STP peak.
5. A verdict with its signals and a "what would change my mind". It also has a provenance rule: every parameter
value must come from a tool or product, with source and valid time, and never
be estimated. Keep both when editing the prompt.

## Timeouts (the "page just spins" failure mode)

Every upstream data fetch carries `signal: upstreamSignal()` (15 s); the
dashboard races each source against 10 s; the discussion against 9 s. Model
calls: a stream must answer in `LLM_CONNECT_MS` (45 s) and never go
`LLM_IDLE_MS` (60 s) silent (`readSSE` watchdog → 504, no buffered retry); a
buffered call gets `LLM_BUFFERED_MS` (95 s, under Cloudflare's 100 s cutoff).
The chat SSE stream sends a `: ping` comment every 15 s, and the browser
abandons a turn after `CHAT_STALL_MS` (75 s) of total silence. New fetches
need a deadline too. Workers Logs are on (`[observability]` in
`wrangler.toml`) so a hang, error or CPU-limit hit can be traced afterwards.

## Aesthetic conventions (keep them)

- Dark, glassy. **Reuse the `:root` CSS custom properties** (`--bg-*`, `--panel*`,
  `--border*`, `--text`, `--muted*`, `--accent`, `--accent-2`, `--ok/--err/--warn`).
  Don't introduce a new palette.
- **Self-contained**: no external CSS/JS/fonts/images. Icons are emoji or inline SVG.
- Responsive: mobile `@media (max-width: 740px)`, wide two-column `@media (min-width: 900px)`.
  Keep `#wxDashboard { overflow-x: hidden }` and make wide content (meteogram, tables)
  scroll within itself.

## Config, secrets, deploy

`wrangler.toml` → `[vars]`: `NWS_USER_AGENT`, `PROVIDER` (`fireworks` |
`meta`) + `MODEL` (must be a model that provider serves; currently
`accounts/fireworks/models/ember-1`), `DEFAULT_LAT`/`_LON`/`_OFFICE`/
`_LOCATION_NAME`, optional `REASONING_EFFORT` / `MAX_TOKENS` / `SUMMARY_MODEL` /
`SUMMARY_EFFORT` (home-screen discussion, default `high`).
`GET /api/health` reports the live provider, model, and whether its key is set.

Secrets (never commit): the active provider's key — `wrangler secret put
FIREWORKS_API_KEY` (PROVIDER=fireworks) or `MODEL_API_KEY` (PROVIDER=meta);
chat + summary both use it — plus `wrangler secret put AIRNOW_API_KEY`
(optional; air quality degrades gracefully without it), `wrangler secret put
ELEVENLABS_API_KEY` (optional; mic input + spoken replies error out
gracefully without it), `wrangler secret put X_BEARER_TOKEN` (optional; adds
local meteorologists' X timelines — see "Around you"). Optional var `ELEVENLABS_VOICE_ID` overrides the
default TTS voice (Rachel, `eleven_flash_v2_5` @ `mp3_22050_32`).

- Run locally: `wrangler dev`  ·  Deploy: `wrangler deploy`.
- **`/api/chat` streams.** The UI posts `stream: true` and gets
  `text/event-stream` back: `data: {type,…}` events (`delta` answer text,
  `reset` drop streamed commentary, `tools` round starting, `tool` one tool
  done, then a terminal `done`/`error` that is authoritative). Without
  `stream: true` it returns the original single JSON body. Both shapes run the
  same `runChatLoop`. Upstream, `callLLM` asks the provider for its SSE stream
  (`readChatStream` for Chat Completions, `readResponsesStream` for Meta, both
  on `readSSE`) and falls back to the buffered call — and stops streaming for
  that provider for the isolate's life — on a 4xx or an unusable stream.
- The chat agent loops up to `MAX_TOOL_ITERATIONS` (12) tool rounds per turn
  with the `TOOLS` schema. History is kept in one canonical
  Chat-Completions shape; `callLLM` translates at the wire and always hands
  back a Chat-Completions-shaped response:
  - **fireworks** (`buildChatBody`): native Chat Completions. Interleaved
    thinking (Ember-1/Kimi and GLM alike) needs the round's `reasoning_content` replayed on the
    assistant message within a turn; `x-session-affinity` pins the prompt cache.
  - **meta** (`buildResponsesBody` / `chatMessagesToResponsesInput` /
    `responsesToChatCompletion`, ported from ha-mcp-gateway's
    `src/llm-providers.js`): the **Responses API**. Reasoning is encrypted and
    must be replayed verbatim across tool rounds (`_reasoning_items`) or the
    API 400s — read the comments on those functions before touching it.
  Both kinds of reasoning are stripped by `stripProviderInternals` before
  anything reaches the client.

## Dev / verify loop (catches what `node --check` can't)

Because a client-side edit can break in ways the outer file's syntax check won't
show, **verify by actually rendering**:

1. Stub `globalThis.caches` (`{ default: { match: async()=>undefined, put: async()=>{} } }`),
   `import` the worker's default export, and wrap it in a tiny `node:http` server
   that forwards each request to `worker.fetch(request, env)` (hits live NWS).
2. Load `http://localhost:PORT/` in headless Chromium (Playwright is available at
   `/opt/pw-browsers/chromium`; import from the global install). Listen for
   `pageerror`, then screenshot desktop (≥1280) and mobile (≤400).
3. Also extract the served `<script>` (last `<script>…</script>`) and run
   `node --check` on it to catch template-literal/escaping bugs.

The polyfills clobber `console` **and `process`** after import, so in Node
harnesses capture output via `node:fs` (write results to a file) rather than
`console.log`, and take anything from `process` (env, `cpuUsage`) via
`import proc from "node:process"` before the worker import. Behind an HTTPS
proxy, run Node with `NODE_USE_ENV_PROXY=1` (and `NODE_EXTRA_CA_CERTS` if the
proxy re-signs) or every upstream fetch hangs. To exercise chat without a key,
wrap `globalThis.fetch` before importing and answer `api.fireworks.ai` with a
scripted SSE stream (tool call round, then content).

## LLM / model notes

- The **app's** chat and summary inference both run on **Ember-1** on
  Fireworks (`accounts/fireworks/models/ember-1`). It is a Fireworks Research
  model built on Kimi K3, tuned to reach K3's quality with shorter reasoning.
  It was chosen over GLM 5.3 Fast (2026-12) for better reading between the
  lines on questions like "will these storms strengthen?".
  - It is a **time-limited research preview**: if Fireworks retires it, chat
    and the discussion fail at the provider (the discussion then falls back to
    its deterministic summary).
  - Pricing per 1M tokens (Fireworks pricing page, 2026-12):
    - Ember-1: $3.00 input / $0.30 cached / $15.00 output.
    - GLM 5.3 Fast: $2.10 / $0.39 / $6.60.
  - It has no Fast tier. In practice, each round's first token arrived in
    about 1 s, and its short reasoning keeps whole turns quick (see the
    discussion timing below).
  - The rollback is `MODEL = "accounts/fireworks/routers/glm-5p3-fast"`. To
    keep Ember for chat only, set `SUMMARY_MODEL` to GLM 5.3 Fast instead.
  - Chat reasons at `"low"` per round (`REASONING_EFFORT` overrides). No
  `temperature`/`top_p` is sent on either provider — Fireworks applies the
  model's own published defaults.
- **Home-screen discussion** (`/api/summary` → `handleSummary`): not a recap
  but an original AFD-style discussion (bold headline, then `NOW` / `NEAR
  TERM` / `SHORT TERM` / `EXTENDED` / `HAZARDS` / `CONFIDENCE — …`
  paragraphs) written at `"high"` effort (`SUMMARY_EFFORT`) from
  `gatherDiscussionInputs`: obs, point forecast, a 72 h 3-hourly gridded table
  (`gridTable`: T/Td/AT/RH/POP/sky/wind/gust/QPF), alerts, the WFO AFD, SPC
  D1–3 at-point + text, D4–8, watches, MDs, WPC, NHC, drought, CPC, AQ,
  sun/moon — fetched in parallel, each capped in size and raced against a 9 s
  deadline; failures are listed to the model as UNAVAILABLE. The packet also
  carries a computed observed-minus-gridded check for the current hour and the
  grid table's time window. `DISCUSSION_SYS` gives the model a working method
  and hard evidence rules (exact numbers only, no synoptic feature no product
  names, no one-value trends, no climatology) — they were written against real
  output that invented a shortwave, rounded POPs and misassigned day/night
  periods, so keep them when editing. A banned-word list ("brings", "stays
  hot", …) was tried and removed: the model dodged it with synonyms, and the
  AFD-register + mechanism-then-effect instruction does the real work. The
  final self-check step names its checks explicitly (length, exact periods, no
  empty HAZARDS) because a generic "check the word count" let 2 of 3 samples
  run long.
  Bump the cache key version whenever the prompt changes. Edge-cached per
  location per hour (`wx-summary.internal/v6`); the client keeps the last
  model discussion in localStorage and shows it dimmed on open while the new
  one generates. The call is buffered, so it must finish inside
  `LLM_BUFFERED_MS` (95 s, under Cloudflare's 100 s no-response cutoff).
  `maxTokens` 10k kept that safe at GLM Fast speeds. Ember-1 has no Fast
  tier, but its short reasoning finished a high-effort discussion in 15 s on
  a live severe day (2026-12-06), and a chat turn with 5–6 tools took
  18–24 s. If the discussion ever starts falling back to the deterministic
  summary, set `SUMMARY_MODEL` to GLM 5.3 Fast or `SUMMARY_EFFORT` to
  `medium`.
- **Muse Spark 1.3** (`PROVIDER = "meta"`, `MODEL =
  "muse-spark-1.3-contributor"`) stays fully wired as the rollback; chat
  defaults to `"minimal"` there. The contributor tier is far cheaper but Meta
  uses that traffic to improve their products; `muse-spark-1.3` (no suffix)
  costs ~12x more and isn't used that way — see ha-mcp-gateway's
  `docs/MUSE-SPARK.md` before assuming contributor is right for a dataset.
- Switching between the two wired providers is a config change (`PROVIDER` +
  `MODEL` + that provider's secret). Adding a third is a real change — wire
  format, auth, and reasoning-replay handling move together;
  `ha-mcp-gateway`'s `src/llm-providers.js` is the reference.
- Choosing which **Claude Code** model develops this repo (e.g. Fable) is set with
  `/model`, independent of anything in this file.
- When building or changing LLM behavior, prefer the latest, most capable models
  and check current model ids/pricing rather than relying on memory.

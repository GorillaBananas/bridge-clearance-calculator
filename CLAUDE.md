# CLAUDE.md - Project Context for Claude Code

## Project Overview
Bridge Clearance Calculator for Auckland's Tamaki Drive - a single-page web application that calculates safe passage times under bridges based on tide data and boat height.

## Current Version
**v11.2 beta** - Displayed in the page footer (search `versionTag` in index.html)

### Version History
| Version | Changes |
|---------|---------|
| v11.2 | Chart inset to the page edge line, so times near midnight can be reached |
| v11.1 | Boat height + safety margin = clearance needed, shown at the top; key and time check use the same total; fading means past only; 20px page edge that respects camera cut-outs |
| v11.0 | Week-calendar redesign: every opening listed, span switch, chart time check, Now strip, LINZ table, beta notice |
| v10.9 | Caution key only when a caution window is listed; closed windows on today's row fade |
| v10.8 | Day rows: chevron, "+1" for the next morning, dots on caution only |
| v10.7 | Hairlines between days in the mobile list; weekday no longer wraps |
| v10.6 | Series stepped over real time so DST days are sampled once and in full; parser reads a fifth tide |
| v10.5 | Passages covering whole days stay one window and every day they cover says so |
| v10.4 | The verdict's date carries the same weight as its time on the wide layout |
| v10.3 | Column title stops claiming a date range, day-list heading and separator on both layouts |
| v10.2 | Verdict and picked day made adjacent, neutral limits panel, "Now" only when now, tide stated on danger verdicts |
| v10.1 | Picked-date panel for dates outside the visible list, midnight-lap fix in the verdict, stale-day guard |
| v10.0 | Planning-first redesign, multi-day forecast, window-merge fix, midnight stitching, caveats section, wide layout |
| v9.3 | Bundled tide data (no CORS proxy needed), payload validation, parser fixes, DST fix, unified Rule of Twelfths, CI, GoatCounter |
| v9.2 | Saved inputs, time shortcuts, collapsible tide chart |
| v9.1 | localStorage caching, force refresh option, error retry panel, multi-bridge prep |
| v9.0 | Removed PWA manifest, CORS proxy fallbacks, time input fix |

**Important**: When making significant changes, update the version in the footer:
```html
<span class="version" id="versionTag">v11.2 beta</span>
```
The floating `validation-badge` is gone; the version now sits in the footer next
to the OBC and map links.

**Note on line numbers**: `index.html` is ~2000 lines and shifts with every change.
Locate code by searching for the function or identifier, not by line number.

## Key Architecture
- Single HTML file (`index.html`) containing all HTML, CSS, and JavaScript
- No build system or external dependencies. One typeface, Geist, ships in
  `fonts/` (SIL Open Font License) and is served same-origin with a system
  fallback, so the page still needs no other host and works on a bad connection.
  Do not add a CDN font.
- Two layers in one script: the **tide engine** (BridgeConfig, TideDataService,
  the parser, the DST offset, the Rule of Twelfths, the window and forecast
  functions) and the **UI layer** below it. The tests extract engine functions by
  name, so keep them as named top-level functions.
- Colours are CSS custom properties, set three times: light, dark by system
  preference, and dark by `data-theme`. Change all three together.
- **Normal website** (not a PWA) - no manifest, no service worker, and there never
  has been one. Do not add one: it hides the address bar and navigation buttons.
- Tide data ships in `tides/` and is served same-origin; LINZ via CORS proxy is a
  fallback only
- Deployed straight from `main` to
  https://gorillabananas.github.io/bridge-clearance-calculator/ - a project page,
  **not** the user root. Asset paths in the page must stay relative (`tides/...`);
  the absolute URLs in the og:/twitter: meta tags must include the subdirectory

## Features

### Tide data resolution (v9.3)
`TideDataService.fetchTideDataForYear(year, forceRefresh)` resolves in this order:

1. **Bundled** - `tides/auckland_{year}.csv`, same-origin, no CORS (2026-2029
   are committed). Preferred even
   on a force refresh: the file is version controlled, so there is nothing fresher
   to fetch. Availability is probed at runtime and memoised in
   `TideDataService.bundledAvailability`; there is no hardcoded list of years.
2. **localStorage cache** - 30 day expiry, skipped on force refresh.
3. **LINZ via CORS proxies** - corsproxy.io → allorigins → codetabs. Unreliable;
   corsproxy.io's free tier is localhost-only and always fails from github.io.

On network failure the cache is used even when force refresh was requested
(`staleFallback: true` on the response). Stale data beats no data.

### Payload validation
`countTideRows()` / `isValidTideCsv()` gate everything that enters or leaves the
cache. A CORS proxy returning an HTML error page with HTTP 200 is rejected rather
than cached, and `getCachedData()` re-validates content as well as age, so a
poisoned cache self-heals instead of serving junk for 30 days.

### Adding a tide year
```bash
./fetch_tides.sh              # current year plus the next two
./fetch_tides.sh 2029         # or a specific year
git add tides/ && git commit -m "Add 2029 tide data"
```
The script validates each download contains a full year of real tide rows before
saving. `.github/workflows/refresh-tides.yml` runs it monthly with `--best-effort`;
a year LINZ has not published yet is skipped, not fatal.

When something changed, the workflow pushes a `chore/refresh-tides-<date>` branch
and **raises an issue** carrying the compare link, rather than opening the pull
request itself. GitHub blocks Actions from creating pull requests unless
*Settings > Actions > General > Workflow permissions > Allow GitHub Actions to
create and approve pull requests* is enabled, and that switch cannot be granted
from the workflow file - the September 2026 run pushed its branch and then died on
`gh pr create` for exactly this reason. Raising an issue needs only `issues:
write`, which the workflow does grant itself. The issue is labelled `tide-data`
and a later run comments on the open one rather than opening a second, so a year
of unmerged refreshes is one thread. If the repository setting is ever enabled,
swapping the issue back for `gh pr create` is a two-line change.

**What auto-extends and what does not**: `availableYears`, the date picker range
and the DST rules are all computed at runtime, so the *code* needs no change for
future years. The *data* does not appear by itself - a year is only bundled once
its CSV is committed. Merge the monthly PR, or run the script by hand. If a year
is not bundled the app still works, but falls back to the unreliable proxy path.

Note the published LINZ files carry a BOM, three header lines and CRLF endings,
while the original bundled 2026 file has none of them. `isLinzDataRow` identifies
rows by content so both shapes parse; `node_extract_tests.js` checks every file in
`tides/` for exactly this reason.

### Passage windows (v10)
`calculateSafeWindows(series, span, boat, margin)` walks the 10-minute series and
returns a run of **consecutive** passable samples as one window. It breaks on any
impassable sample: before v10 the joiner glued runs up to 1.5 hours apart, so a
short closure around a weak high tide was reported as continuous passage. That
was safety-relevant and is covered by "Fix 7" in `node_extract_tests.js`.

Each window carries `safeStart`/`safeEnd` (the stretch clearing the safe floor,
or null), `hasSafeCore`, `best` (the lowest tide in the window) and
`minClearance`/`maxClearance`.

### What "safe" means (v10.0)
`SAFE_CUSHION_M` (0.5) is a **floor on total clearance above the bare boat, not
an addition to the skipper's margin**. A moment is safe once clearance reaches
`max(margin, SAFE_CUSHION_M)`; `safeSpareThreshold(margin)` returns the spare
still needed, `max(0, SAFE_CUSHION_M - margin)`.

| Margin | Fits at all | Safe from | Caution band |
|--------|-------------|-----------|--------------|
| 0.00 | boat | boat + 0.50 | 0.50 wide |
| 0.30 | boat + 0.30 | boat + 0.50 | 0.20 wide |
| 0.50 | boat + 0.50 | boat + 0.50 | none |
| 1.00 | boat + 1.00 | boat + 1.00 | none |

Before this the two stacked: a 0.30m margin was only called safe at 0.80m of
clearance, which double-counted the skipper's own decision. The safe boundary
must not move with the margin while the margin is under the floor - "the safe
boundary is the same clearance whatever the margin below the floor" in
`node_extract_tests.js` pins exactly that.

At or above the floor there is no caution band at all, so the UI drops the amber
entry from the legends (`cautionPossible()`) and a window with no caution
shoulders reports its duration rather than repeating its own times.

Windows are reported from the first to the **last** moment the data shows the boat
fits, never to the sample after it. The true edges lie within the ten minutes
either side; naming the inner bound is the conservative direction and the only one
the data supports.

### Multi-day forecast (v10)
`computeDayForecast(startDate, count, span, boat, margin, forceRefresh)` returns
one entry per day: `{ date, points, series, windows, prevAnchor, nextAnchor,
unavailable }`. Each day is interpolated against its own neighbours, so day-edge
times are interpolated rather than held flat. Year CSVs are fetched once per year
the range spans (`yearCsvCache`), so a fortnight costs one or two fetches; a range
crossing 31 December pulls both years. A day past the published range comes back
`unavailable: true` instead of throwing.

`stitchWindowsAcrossMidnight(days)` joins a window ending 23:50 to one starting
00:00 the next day. Windows are computed a day at a time, so without this a
passage running past midnight looks like one closing at midnight plus a short
"caution throughout" window the next morning. The UI always loads `count + 1` days
so the last visible day can be stitched too.

It carries the open window forward rather than comparing adjacent days, because
joining day N to day N+1 **empties** N+1 when that was its only window - which is
what a passage covering a whole day looks like. Pairwise iteration then had no
trailing window to chain from and stopped (issue 13). `endsAtDayEnd` and
`startsAtDayStart` are extracted by `node_extract_tests.js` alongside it, so they
must stay named top-level functions.

### The interface (v11)
The page answers one question: when does my boat fit? The owner's rules:

- **Report outcomes. Never suggest a trip or a time.**
- **Every opening counts the same, light or dark.** Most days have two. Over a year
  of tides, a panel that favoured daylight left an opening off 76% of days.
- **The chosen span is always visible**, and named beside results.
- Core information only. Before adding a figure, ask what it helps to decide.

Reading order: boat height + margin = what you need, span, `#nowLine`, the week, the day, the LINZ table,
the caveats, the beta notice.

- `renderNow` - the strip about this minute. It sits above the dates because it is
  not about the week shown.
- `renderWeek` - seven day columns on a 24-hour clock. `.shade` is the
  band behind the hours outside `sunTimes`; openings are faded only when past. Every opening prints its times: inside the block when they fit, just
  outside when they do not. Check 360px and a short opening after touching `label`.
- `renderPlan` - the picked day: its openings, then the curve, then the time check.
- `drawCurve` - clearance, not tide, so above the line means the boat fits. The line
  is a smooth curve through the published points; every figure comes from the engine.
- `renderCheck` / `setCheck` - the result at a time the skipper chose.

**Everything named on screen comes from `samplesOf()` and `runs()`**, not from a
window's `safeStart`/`safeEnd` (see issue 16). At margins of 0.5m and over the two
agree exactly; the engine's windows remain what the tests pin.

`load()` always fetches a day either side of the week, so openings that cross
midnight stay whole. `ui.near` is the same run around today, for the Now strip.

### Touch on the chart (v11)
`touch-action: pan-y` leaves vertical movement to the page. Nothing changes until a
finger is clearly going sideways, so a swipe that becomes a scroll does not move the
time. The chart keeps to the page gutters, with 12px of touch area beyond them: full
width put midnight on the screen edge, under the phone's back-swipe. The SVG has `pointer-events: none` for a reason: see issue 17.

### Multi-Bridge Support (Prepared, not published)
- `BridgeConfig` object supports multiple bridges
- Currently only Tamaki Drive is configured
- UI not yet implemented - ready for future expansion

## Known Issues & Solutions

Issues up to 15 describe v10 and earlier. Those about v10's panels name render
functions that v11 removed; the lessons still hold.

### 1. Tide data stopped loading (fixed in v9.3)

**Problem**: The app fetched LINZ CSVs only through free CORS proxies.
corsproxy.io's free tier became localhost-only, so it always failed from
github.io; allorigins and codetabs are rate-limited with no SLA.

It stayed broken because proxy responses were cached with no validation: an HTML
error page returned with HTTP 200 was stored as tide data and served for 30 days,
surfacing as a misleading "No tide data found" rather than a fetch error.

**Solution**: tide data is bundled in `tides/` and served same-origin; every
payload is validated before use or caching; the cache purges entries that no
longer parse.

### 2. Parser dropped 1-2 January (fixed in v9.3)

**Problem**: `parseLinzCsv` started at `for (let i = 2; ...)`, blindly skipping two
lines. The bundled CSV has no header at all, so 1 and 2 January silently returned
zero tide points.

**Solution**: `isLinzDataRow()` identifies data rows by content (>=6 fields, valid
day/month/year), and the loop starts at `i = 0`. Files with 0, 2 or 3 header lines
now parse identically. Malformed times and non-finite heights are skipped rather
than flowing into the clearance maths as Invalid Date / NaN.

### 3. DST transition days were an hour out (fixed in v9.3)

**Problem**: `getNZTimezoneOffset` resolved the offset per-day rather than
per-time, so tides between 00:00 and the changeover on the two transition days
each year got the wrong offset. Safety-relevant.

**Solution**: the offset is resolved against the tide's own wall-clock time.
DST starts on the last Sunday of September at 02:00 NZST, and ends on the first
Sunday of April at 03:00 NZDT. The ambiguous 02:00-02:59 hour in April is treated
as the first (NZDT) pass, which is what LINZ publishes.

### 4. Two interpolation methods disagreed (fixed in v9.3)

**Problem**: `generateHourlyTideData` interpolated linearly while
`interpolateTideHeight` used the Rule of Twelfths, so "Find Times" and the chart
disagreed with "Check Now" by up to ~20% of tidal range on the same minute — while
the page claimed Rule of Twelfths throughout.

**Solution**: one `ruleOfTwelfthsHeight(before, after, targetTime)` used by both.
It applies the twelfths curve across the *actual* interval between two tide
points (matching the Python reference in `real_linz_verification_tests.py`), so it
lands exactly on the next tide height instead of overshooting on long intervals.

### 5. Day-edge windows reported flat heights (fixed in v9.3)

**Problem**: `fullDayTideData` was computed before the adjacent-day points loaded,
and never recomputed, so times before the day's first tide or after its last were
held flat at the nearest height.

**Solution**: the 10-minute series is generated after `nextDayFirstPoint` and
`prevDayLastPoint` resolve, over `buildInterpolationPoints()` — the day's tides
plus both adjacent anchors, in time order.

### 6. Time Input Field - Backspace/Delete Not Working (moot since v10)

**Was**: a free-text time field auto-inserted a colon and fought deletion. The fix
detected whether the user was deleting or adding characters.

**Now**: the field is gone. Date and time are native `<input type="date">` and
`<input type="time">` sitting invisibly over the design's readouts, so the
platform picker does the parsing and there is no colon logic to get wrong. Do not
reintroduce a text time field.

### 7. PWA Mode Hiding Browser Controls

**Problem**: a web app manifest caused standalone mode on some devices, hiding the
address bar and navigation buttons.

**Solution**: no manifest, no service worker. Do NOT add one.

This is also why there are **no reminders**. The design in `design/` specifies a
local notification 30 minutes before a window closes, but a notification
scheduled for a future time can only be delivered from a service worker, so the
feature was cut rather than faked. If it ever comes back, an `.ics` download with
a `VALARM` is the way to do it without a service worker.

### 8. Windows spanned periods the boat did not fit (fixed in v10.0)

**Problem**: `calculateSafeWindows` joined runs of passable samples up to 1.5
hours apart, and `findBestTimes` carried a second copy of the same joiner. A
short closure around a weak high tide was therefore reported as one continuous
window, telling a skipper the passage was open when it was not. Safety-relevant.

**Solution**: a window is a run of consecutive passable samples and breaks on any
impassable one. The duplicate joiner is gone; both call sites share the function.

### 9. Windows running past midnight looked like two (fixed in v10.0)

**Problem**: windows are computed a day at a time, so a passage from 19:10 to
00:50 came back as one window closing 23:50 and a separate "caution throughout"
window opening 00:00 the next morning. The first read as closing at midnight.

**Solution**: `stitchWindowsAcrossMidnight` joins them, and the closing time
carries a weekday when it lands on a different day.

### 10. A date outside the list had no windows or tide times (fixed in v10.1)

**Problem**: picking a date beyond the 7/14-day list gave a verdict for the chosen
minute and nothing else - no windows for that day, no published tide times. The
detail existed only in the desktop rail card (`renderDayCard`), which is hidden on
mobile, and even on desktop it lost to any day the user had expanded in the week
grid. Reproduction: set a boat height, pick a date a month out, look for that day's
windows. Not safety-relevant in itself - nothing shown was wrong - but it left a
skipper planning a trip a fortnight out with only the single minute in the picker.

**Solution**: `renderPickedDay()` renders the day detail under the verdict in both
layouts; `renderDayCard` no longer duplicates it beside the week grid.

### 11. A green panel under a red verdict, and a false "Now" (fixed in v10.2)

**Problem**: two faults in the same sentence under the verdict.

`.limits` was painted `var(--safe-softer)`, the safe green, whatever the verdict
said. On a danger verdict the page showed DANGER in red and then a green panel
directly beneath it. Reproduction: any date and time the boat does not fit.
Safety-relevant: green means safe everywhere else on the page.

The same line read `Now 3.14 m and falling`, but its figure is
`tideAtMoment(day, selectedMoment())` - the tide at the *selected* moment. On any
other date or time the word "Now" was simply false. Reproduction: pick a date
next month, note the verdict's time, read the sentence below it. Safety-relevant:
it states a water level for the present that is not the present's.

**Solution**: the panel is neutral (`--card`), since it states the safe *and* the
danger threshold and wearing either colour misreads it. `momentIsNow()` gates the
wording, so it reads "Now" only within a minute of the real clock and "At 11:24 it
is ..." otherwise. `renderRailLimits` was already correct - it reads the real
clock - and is unchanged.

`renderShortfallTail` now leads with the tide height, as the safe verdict does.
The danger verdict was the one case that never stated the height it was judging,
which left that figure to the limits line below it and, on the wide layout where
that line is hidden, to nowhere at all.

### 12. The column title claimed a range it was not showing (fixed in v10.3)

**Problem**: `renderWide` wrote "Passage windows, 4 – 10 Sep" into `#mainTitle`
from the visible list's range. With a date picked outside that list, the column
below the title led with a verdict and a full day's detail for, say, 30 September
- under a title saying 4 – 10 September. Reproduction on a wide viewport: pick a
date a month out and read the title above the red panel. Not safety-relevant in
the arithmetic, but it mislabels which date the figures under it belong to.

The same layout had no heading over the week grid and no rule before it, because
`.days-head` was `display: none` on wide, so a picked date's detail ran straight
into the seven-day list with nothing marking the change of subject.

**Solution**: the title is static; the range moved to `renderDaysHeading()`, on
the heading of the list it describes. `.days-head` shows on both layouts, with the
rule and a heading weight that holds against the cards above it.

### 13. Days inside a long passage read as closed (fixed in v10.5)

**Problem**: with a short boat the tide blocks passage rarely, so a window can run
for days. `stitchWindowsAcrossMidnight` joined day N's trailing window to day N+1's
leading one and shifted it off N+1 - emptying that day when it was its only window.
The pairwise loop then found no trailing window on N+1 and stopped, so one passage
came back cut into pieces, each falsely closing at midnight, with the days between
holding nothing. Every render site read `day.windows`, so those days printed
**"No passage this day"** while passage was in fact open around the clock.

Reproduction, as reported: **boat 3.20 m, margin 0** over 4-10 September 2026. The
tide clears 3.20 m except around the higher springs, so Saturday and Monday were
open end to end and both printed "No passage this day", while Friday's window
showed a false close at 23:50 Saturday. A second reproduction at boat 2.70 m,
margin 0.30 is starker: four of seven days claimed no passage and the rest showed
47h 50m windows starting at 00:00, when the true state was one passage running the
whole week.

What decides whether this bug appears is the **clearance the boat needs**, not the
boat height alone: passage closes whenever the tide exceeds `6.2 - (boat + margin)`,
so at 3.20 m needed the cut-off is a 3.00 m tide and whole days clear it, while at
3.50 m needed the cut-off is 2.70 m and every high tide in that week blocks. When
reproducing, work from the required clearance.

Safety-relevant in the direction of saying closed when open - it does not put a
boat under the bridge unsafely, but it hides passage a skipper is entitled to see,
and the false midnight closes are the failure issue 9 was meant to end.

**Solution**: the stitcher carries the open window across the days it swallows, so
a passage stays one window however long it runs. `lapCovering` and `windowsToShow`
give every render site the window covering a day, not only the ones opening on it.
Two tests in `node_extract_tests.js` pin it: a four-day fixture must come back
`1,0,0,0` windows with the passage ending on the day it truly closes, and an
unavailable day must break the chain rather than be joined across.

### 14. Daylight-saving days were sampled twice, or not at all (fixed in v10.6)

**Problem**: `generateHourlyTideData` built its series from 144 constructed
wall-clock slots, `new Date(y, m, d, hour, minute)` for hour 0-23. A local day is
not always 24 hours.

On the day the clocks go **forward** the 02:00 hour does not exist, so those six
slots silently resolved to 03:00-03:50 - putting that hour in the series twice, out
of order. `calculateSafeWindows` then reported a second window inside the first:
on 27 September 2026 with a 5.00 m boat the list showed `00:10 - 03:10` followed by
`03:00 - 03:10`. Reproduction: any boat that stops fitting during the 03:00 hour on
a spring-forward day. Not safety-relevant - the duplicate lies inside a real window
- but plainly wrong.

On the day they go **back** the repeated 02:00-02:59 hour was never sampled, so 70
minutes of real time went unexamined. A closure falling entirely inside that hour
would have been invisible, which is the same failure as issue 8 and is the
dangerous direction. It has not bitten: the tide runs monotonically through that
hour on all four bundled fall-back days, so nothing hides there yet. That is the
tide's phase, not the code's doing.

**Solution**: step **real time** from one local midnight to the next -
`new Date(y, m, d)` to `new Date(y, m, d + 1)`, in 10-minute increments. A day
comes out 138, 144 or 150 samples long as it should. `renderDayCurve` and
`renderWeek` divided by a hardcoded 86400000 to place a time on the day; both now
use the real day length.

### 15. A fifth tide in a row was dropped (fixed in v10.6)

**Problem**: `parseLinzCsv` read a fixed four time/height pairs per row. A 25-hour
day can hold five, and one does in the bundled data:

```
4,Su,4,2027,00:01,1.2,05:24,2.9,11:22,1.1,17:46,2.9,23:47,1.1
```

The 23:47 low was dropped, so the evening interpolated from the 17:46 high straight
to the next morning's high: the water was held near 2.9 m all evening when it
actually fell to 1.1 m. **A real 4h50m passage window, 19:00 to 23:50, did not
appear at all.** Reproduction: 4 April 2027, any boat needing 3.5 m or so.

Safety-relevant. Here a *low* was dropped, so the app over-stated the water and
hid a window - the conservative direction. Drop a *high* instead, which the same
bug would do on a five-tide day that opens and closes with a high, and the app
would under-state the water and show passage under a bridge that was too low.

**Solution**: iterate every pair the row carries rather than the first four.

### 16. "Safe" was claimed across a stretch that was only caution (fixed in v11.0)

**Problem**: `safeEnd` is the *last* safe sample in a window, not the end of the
first safe stretch. With a margin under 0.5m, a weak high tide can drop the middle
of a window into caution while the boat still fits. The page printed
"safe 09:00-19:00" straight across it. Safety-relevant: it overstated clearance.

**Solution**: the UI reads runs of equal samples (`runs`), so a clear stretch ends
where it ends. The engine is unchanged. Margins of 0.5m or more were never affected,
as they have no caution band.

### 17. A drag on the chart lost the finger (found and fixed while building v11.0)

**Problem**: the curve is redrawn on every move. A touch that began on an SVG shape
lost its target when that shape was replaced, so the drag stopped at the chart edge.

**Solution**: `pointer-events: none` on the SVG and pin, so the touch belongs to
`#curve`, plus `setPointerCapture`. Do not put handlers on the drawn shapes.

## Remaining known issues

**Times in the repeated hour of a fall-back day are ambiguous.** When the clocks go
back, wall-clock 02:00-02:59 happens twice, and the page shows plain local times.
On 5 April 2026 a 5.00 m boat sees a window written `02:50 - 03:40`; both times are
correct, but the reader cannot tell which 02:50 is meant, and the window really
runs 1h50m rather than the 50m the two times imply. The underlying instants are
right - only the label is ambiguous. Fixing it means printing NZDT/NZST on that one
day a year.


**The page assumes the device is set to New Zealand time.** Tide instants are
built from NZ wall-clock plus the NZ offset, but `generateHourlyTideData` builds
its 10-minute series over the browser's local midnight-to-midnight. On a device
set to another timezone the day boundaries and "now" drift. This predates v10 and
is unchanged by it; the tests run under `TZ=Pacific/Auckland`. Not safety-relevant
for the intended audience, who are in Auckland, but worth knowing.

When adding an issue, record the reproduction and whether it is safety-relevant.

## Important Code Locations

Search by identifier - line numbers move.

| Feature | Search for |
|---------|-----------|
| Multi-bridge config | `const BridgeConfig` |
| Tide data service | `const TideDataService` |
| Bundled-first resolution | `fetchTideDataForYear` |
| Bundled file fetch | `fetchLocalCsv` |
| Payload validation | `countTideRows`, `isValidTideCsv` |
| Cache management | `getCachedData`, `setCachedData` |
| Year range | `get availableYears` |
| Error panel & retry | `#errorPanel`, set in `load` |
| CSV parsing (LINZ format) | `function parseLinzCsv`, `isLinzDataRow` |
| NZ timezone / DST | `getNZTimezoneOffset` |
| Interpolation | `ruleOfTwelfthsHeight`, `interpolateTideHeight` |
| 10-minute series | `generateHourlyTideData`, `buildInterpolationPoints` |
| Passage windows | `calculateSafeWindows`, `SAFE_CUSHION_M` |
| Midnight-crossing windows | `stitchWindowsAcrossMidnight` |
| Multi-day forecast | `computeDayForecast`, `yearCsvCache`, `getDayPoints` |
| High/low labelling | `classifyTidePoints` |
| UI state | `const ui = {` |
| Load a week | `async function load` |
| Samples and runs behind every time shown | `samplesOf`, `runs`, `clip` |
| Openings for a day | `openingsOn` |
| Result at one time | `outcome` |
| Now strip | `renderNow`, `#nowLine` |
| Week calendar | `renderWeek` |
| Day panel, curve, time check | `renderPlan`, `drawCurve`, `renderCheck` |
| Chart touch handling | `curve.onpointerdown` |
| LINZ table | `#linz`, `#linzRows` |
| Sunrise and sunset | `sunTimes` |
| Caveats and beta notice | `id="caveats"`, `id="beta"` |
| Analytics | `data-goatcounter` |

## Data Sources

- **Bundled**: `tides/auckland_{year}.csv` in this repo (currently 2026-2029).
  The 2026 file was refreshed from LINZ in September 2026; the edition shipped
  before that was out by up to 0.10 m on 124 of its 1,410 tide points, which is
  what the monthly workflow exists to catch
- **LINZ (fallback)**: `https://static.charts.linz.govt.nz/tide-tables/maj-ports/csv/Auckland%20{year}.csv`
- **Year range**: `minYear` (2024) to the current year + 2, computed at runtime.
  The `#tideDate` picker's `min`/`max` are set from the same range.
- **Format**: CSV with day, weekday, month, year, and time/height pairs per row.
  Usually four, three on some days - and **five** on the 25-hour day the clocks go
  back, which `4,Su,4,2027,...` is in the bundled data. Read every pair the row
  carries; a fixed four drops a real tide (issue 15). No header in the LINZ files,
  but header lines are tolerated.

## Testing

```bash
python3 validation_tests.py
python3 real_linz_verification_tests.py
python3 obc_verification_tests.py
python3 comprehensive_tests.py

# Using the real functions extracted from index.html
TZ=Pacific/Auckland node node_extract_tests.js   # tide data path and parser
node obc_chart_verification.js                   # against the OBC published chart
```

`obc_chart_verification.js` is the external check: every cell of the OBC Bridge
Gap Calculation Chart, transcribed verbatim (11 ranges × 7 hourly steps, both
spans, rising and falling — 407 values). The chart states it uses the Rule of
Twelfths and a 6.2m gap at chart datum, +0.3m for the High span, which is what
the app implements. On half-cent rounding boundaries the app displays the
conservative cent; the test asserts it never shows more clearance than the chart.

Beware `obc_verification_tests.py`: despite the name, its "OBC reference values"
are re-derived from the same subtraction the app performs, so its 0.00% error
figure is circular. It tests arithmetic, not agreement with OBC.

**On checking the window maths without circularity.** The suites above all share
the app's own interpolation, so agreement between them proves less than it looks.
The way to check it properly is a second implementation written from the stated
method - own CSV parser, own Rule of Twelfths, own window derivation, no code in
common - compared against `computeDayForecast` over a sweep of required clearances
and start dates. Done for v10.5 over 350 day-forecasts: exact agreement, except on
the two days a year the clocks change, where the naive version was out by 10-20
minutes at a window edge until it interpolated over *real* elapsed time rather than
the wall-clock difference. That is the issue 3 fix, confirmed from outside the app
for the first time. If you touch `ruleOfTwelfthsHeight`, `generateHourlyTideData`
or `calculateSafeWindows`, rebuild that check rather than trusting the suites.

The v10.6 audit went further: the real UI was driven across 12 boat heights, 4
margins, both spans and 6 simulated dates - 576 states, 4,032 rendered day rows -
and every window **as displayed** was compared against the independent
implementation. That is what found issues 14 and 15; neither was visible to the
suites, because they share the app's own sampling. Keep that in mind before
trusting a green run.

`node_extract_tests.js` pulls the shipped functions and `TideDataService` out of
`index.html` by brace matching and runs them against `tides/auckland_2026.csv`
with stubbed `fetch` and `localStorage`. It covers the resolution order, proxy
call counts, HTML payload rejection, cache self-healing, parser edge cases, DST
transition days, interpolation agreement, the window rules, the multi-day
forecast and the midnight stitching. It can extract `async function`s and
single-line `const`s (`extractConst`), so tests read the app's own thresholds
rather than a copy of them.

To cover a new engine function, add its name to `FUNCTIONS` and destructure it
from `api`. Anything the UI layer touches (`document`, `window`) cannot be
extracted this way - keep engine functions DOM-free.

Everything runs in CI on every push and pull request
(`.github/workflows/tests.yml`). GitHub Pages ships from `main`, so that workflow
is the only gate before the live site.

## Common Debugging

### Check TideDataService and cache status
```javascript
TideDataService.logStatus()
TideDataService.getCacheStatus()
```

### Clear all cached data
```javascript
TideDataService.clearAllCache()
```

### Force fetch fresh data for a year
```javascript
TideDataService.fetchTideDataForYear(2026, true).then(r => r.text()).then(console.log)
```

### Check where data actually came from
```javascript
TideDataService.lastDataSource        // 'bundled' | 'cache' | proxy name
TideDataService.bundledAvailability   // { 2026: true, 2027: false }
TideDataService.isBundledAvailable(2027)
```

### Check BridgeConfig
```javascript
BridgeConfig.getCurrentBridge()
BridgeConfig.getAvailableBridges()
```

## Caveats and the beta notice

`#caveats` explains the Rule of Twelfths, what the figures leave out, and what
"clear" and "tight" mean. `#beta` is the always-visible notice the **Beta\*** tag
links to. **Do not remove or weaken either**: they are the page's only statement of
what the numbers are worth.

## Future Enhancements

### To add a new bridge:
1. Add an entry to the `BridgeConfig.bridges` object
2. Add a bridge selector to the header
3. Have `setSpan()` and `renderSettings()` read the selected bridge - they
   already read spans from `BridgeConfig.getCurrentBridge()`, so span names and
   clearances need no code change

## The design source

`design/` is the bundle v10 was built from, kept for history. v11 does not follow it.

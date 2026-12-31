# GSO Analyzer Pro — Changelog

## V1.3.1

### GCTS timeline

- A converged scan now always records a dated timeline entry for the scanned NB:
  if the highest valid GCTS number is unchanged, the entry is written with the
  current value (difference "0"). Multiple scans on one day collapse into a
  single entry per date (timeline rows are keyed by date).
- A timeline row therefore always reflects a real measurement: NBs skipped
  because no scope is active, and scans aborted by network errors, still get
  no entry.

## V1.3.0

### Register Sync (new)

- On startup (and via the new **Sync Register** toolbar button), the app downloads the
  online NB register at `https://www.gso.org.sa/nb/notified-body-list?orderBy=number&page=N`
  (9 pages, deterministic order) and diffs it against the local `data.json`.
- Handles the diff according to configurable rules:
  - **Empty local list** → offers to pull the complete listing from scratch (full rebuild).
  - **New NB entries** → added one by one after individual confirmation, with the
    proposed shortname shown for approval.
  - **Scope/status changes** → applied silently, every change written to the system log.
  - **Name changes** → confirmed per NB; the previous name is preserved in a new
    `nb_previous_names` tag. Corrupted names (`********`) are repaired automatically
    without confirmation.
- Sync aborts gracefully on network errors (3 retries with increasing backoff per page,
  300 ms pacing between pages) and verifies the parsed page count against the
  "Found N Results / for X Pages" markers.
- Register-side duplicates (currently NB-0008 lists two companies) are detected and
  skipped; anomaly count is logged.
- **Dump List HTML** (Diagnostics section) saves the first register page to
  `register_dump.html` and reports exactly how many NBs the parser recognized,
  for calibration.

### Data model v2

- New scopes added: **MS-SC** (e-scooters) and **MS-GA** (gas appliances).
- "Electrical Appliances - MS" now has **its own tag MS-LV** (separate from WER).
- **Per-scope status**: each scope carries its own value
  (notified / suspended / withdrawn / empty if scope off). Legacy files without
  statuses are migrated automatically (active scope without status → "notified");
  no manual conversion needed.
- Aggregate status per NB (priority: notified > suspended > withdrawn > expired).
- Names: new `nb_previous_names` array; countries normalized to **ISO-2 codes**.

### Status display

- Scope tags in the list are color-coded per request:
  notified = green, suspended = yellow, withdrawn = red, expired = grey.
- NBs with **no active scope** (nothing set to "notified") are shown muted and are
  **excluded from GCTS scans** until at least one scope becomes active again;
  skipped IDs are logged. The scannable count is shown next to the record count.

### Shortnames

- Rule: group name + ISO country code (e.g. "SGS Gulf Limited", UAE → `SGS-AE`).
  Acronym in company name wins (e.g. `(MOTABAQAH)` → `MOTABAQAH-SA`); a 36-entry
  group dictionary handles known groups; Chinese branches disambiguate by city
  (SGS-SZ / SGS-SH / SGS-GZ).
- **Existing shortnames are kept.** Once a shortname has been manually edited
  (`nb_shortname_manual`), register sync never overwrites it.
- **One-time cleanup** on first start (confirm dialog, flag persisted in `config.json`):
  proposes `-KSA` → `-SA` and `-UK` → `-GB` suffix renames (collision-checked),
  normalizes country fields to ISO-2, and reports corrupted names awaiting
  register-sync repair.

### Bugfixes (from the V1.2.1 review)

- New **Affiliation** column (between Country and Scopes) showing each NB's
  corporate group as a short name (TUV Rheinland, TUV SUD, TUV Austria,
  TUV NORD, TUV, DEKRA, Nemko, Intertek, SGS, UL, Cotecna, Bureau Veritas,
  Eurofins, BSI, IMQ) or `Government` (ministries/authorities, e.g.
  MOTABAQAH) / `Independent` as fallback - for analysis. The affiliation is
  guessed from the NB full name: on register-sync additions, when an NB is
  created manually (guessed as soon as the full name is saved), when the
  register reports a name change, and for records loaded from a data file
  that has no `nb_affiliation` yet. Existing values are never overwritten
  automatically; the editor pane shows the field (stored value, or the guess
  on save when left empty). The column is resizable/auto-fit like the others
  (new `nb_affiliation` key in `columnWidths`) and sortable; CSV export gains
  an `Affiliation` column.

- Register sync wiped per-scope status values on update: a status-type change
  (same scope still active but e.g. notified → suspended/withdrawn) wrote
  `undefined` into `nb_status_<key>` (the change record carried the new value
  in `to` but not in `status`, which only scope-add changes had). The key then
  disappeared from `data.json` on the next save/reload and defaulted back to
  `notified` - so those statuses could never be updated. The change records
  are uniform now, and the scope flag is only written for genuine scope
  add/remove changes.
- Legacy-format `data.json` support: older files store a scope's status inside
  the `nb_scope_<key>` flag itself (e.g. `"nb_scope_toys": "suspended"`) with
  no `nb_status_<key>` entry; the loader used to coerce the flag to `true` and
  invent `"notified"` for it. The status is now taken from the string flag
  (`suspended`/`expired`/`withdrawn`/`notified`) when the status key is
  missing - an explicit `nb_status_<key>` still wins when both exist.
- Status recognition from register cards is tolerant of variants: badge title
  texts like `"null Suspended"` (leading `null` prefix) are stripped inside
  `statusFromText`, and word prefixes (e.g. "Suspended in Part,",
  "Withdrawn partially") map to the base status instead of failing.
- Register sync no longer overwrites an existing known scope status with an
  assumed one: when a card's status cannot be read from the badge title, an
  already-active scope keeps its current status; only genuinely new scopes
  default to `notified`.

- Table frame size no longer flips between full-height and capped height on
  every table re-render (row click, scan update): the height is now computed
  from the container and log pane sizes and assigned idempotently, instead of
  being alternately set and cleared (`clientHeight`-comparison oscillation).
- Inactive NBs (no active scope) with an unknown/zero GCTS number are now
  included in a full scan so their GCTS count is probed at least once instead
  of remaining 0; they are skipped (and logged) only when their GCTS number is
  already known.
- New **Import Timeline** action (Diagnostics pane): reads an existing
  `data.json` (older export or backup) and merges only the GCTS timeline data
  (`nb_number_gcts_timeline`, alternate `nb_gcts_timeline` accepted) into the
  current data - dates already present are untouched, missing dates are added.
  Records are matched by NB number (digits-only, so `"NB-0001"` in an old file
  matches `"0001"`). If `nb_number_gcts` in the current data is 0 and the
  imported file has GCTS values, the latest timeline value fills the current
  GCTS number; a timeline-less old file contributes a single snapshot dated
  with the import date. Finish with a summary log line; unmatched records are
  reported.

- Table columns are now resizable: drag the right edge of any column header
  (cursor turns into a column-resize arrow) to set its width, or double-click a
  column header to auto-fit the column to its content. Widths are persisted in
  `config.json` under the new optional `"columnWidths"` key (per column key:
  `id`, `nb_shortname`, `nb_fullname`, `nb_country`, `scopes`,
  `nb_status_agg`, `nb_number_gcts`) and restored at startup. The new default
  for Full Name is 240 px so the Scopes and GCTS Max columns fit on narrower
  windows, and the table container now scrolls horizontally instead of hiding
  overflow when total widths exceed the window.

- Pressing Enter while editing an NB in the sidebar (short/full name, country,
  affiliation, GCTS max, ID) unexpectedly started a full register scan: IE8
  triggers the page's default button from a focused text input, and in a
  form-less HTA document that lands on the toolbar's first button, "Start Scan".
  Enter in any text field or status dropdown is now captured at document level:
  in the sidebar editor it commits the edit (same as clicking Save), everywhere
  else it is simply ignored, and the two scan/sync toolbar buttons are declared
  `type="button"` so they can no longer be activated implicitly.

- Register parser updated to the current live list markup (re-verified against
  gso.org.sa, 87 results / 9 pages): NB numbers are now split across inline
  tags (`NB&hyphen;<span>0001</span>`) and previously produced zero recognized
  entries; badge statuses are read from the badge `title` attribute
  ("null Notified" / Suspended / Withdrawn / Expired) instead of assumed;
  duplicate NB-0008 (two companies) is reported and skipped per anomaly rules.

- Table sort by the Status column crashed in HTA with
  "Object doesn't support property or method 'indexOf'" (IE8 has no
  `Array.prototype.indexOf`); replaced with an ES3-safe `statusRank()` lookup.
  Because the sort key stayed on Status, the same crash aborted the scan right
  after the first NB completed (the `renderTable()` call inside the scan loop
  re-threw and broke the timers) - both reported symptoms are fixed by this.

- HTTP layer resilience on corporate networks: the engine is now configurable
  via the new optional `"httpEngine"` key in `config.json`, read at startup:
  - `"auto"` (default) — `MSXML2.ServerXMLHTTP.6.0` first; on any transport
    failure it retries once via `MSXML2.XMLHTTP` (per-user WinINET/IE proxy) and
    then prefers that engine for the rest of the session;
  - `"user"` — always `MSXML2.XMLHTTP`, i.e. exactly the V1.2.1 behavior, for
    proxy-only networks where the direct WinHTTP route is blocked;
  - `"server"` — always `ServerXMLHTTP` with explicit timeouts, no fallback.
  An optional `"proxy": "server:port"` key in `config.json` makes `ServerXMLHTTP`
  connect through a named proxy (`setProxy`), and network-failure log lines now
  include a hint about WinHTTP vs IE proxy configuration.
- File writes (`config.json`, `data.json`, CSV exports, register dump) now fall back
  to a FileSystemObject writer when `ADODB.Stream` is blocked by Windows security
  zones (the classic "Safety settings on this computer prohibit accessing a data
  source on another domain" error on HTA files carrying Mark-of-the-Web), and the
  log points users to Properties \u2192 Unblock.
- `checkUrl` now throws on HTTP status != 200 instead of treating any response
  body as "EXISTS".
- HTTP layer: `MSXML2.ServerXMLHTTP.6.0` with explicit timeouts
  (5 s / 5 s / 10 s / 30 s), fallback to `MSXML2.XMLHTTP`, no-cache headers added.
- Scan engine:
  - network errors are treated as inconclusive (3 retries with 2 s x n backoff);
    the NB is skipped after that and the current `max` is **never lowered** on error;
  - upper-boundary extension: on convergence the app probes one step above the
    current minimum and extends the search range if a certificate exists there
    (max 10 extensions);
  - deleting a record mid-scan no longer crashes the scan loop.
- File safety: atomic writes (`.tmp` + rename with rolling `.bak`), dated backup
  of `data.json` before every sync that changes data, UTF-8 BOM tolerated on read,
  `JSON.parse` with `eval` fallback, log capped at 500 lines.
- Validation: GCTS input must be a non-negative number (no silent 0), NB ID must be
  4-6 digits, scan step (100-1,000,000) and threshold (0-10,000) range-checked in
  both `config.json` loading and the Settings pane.
- UI: sidebar buttons/selects disabled until a record is selected, delete clears the
  selection instead of jumping to the first record, GCTS field is a text input
  (reliable in HTA), renamed IDs keep their "updated this session" highlight.

### Verification

- JavaScript extracted and validated with `node --check` (ES3-compatible, IE8-safe).
- Parser tested against the live register structure: 87 results / 9 pages markers,
  Unicode hyphen in NB numbers (`NB-0055` uses U+2010), duplicate NB-0008, all
  six scope labels including MS-SC / MS-GA / MS-LV.
- Migration tested against the provided `data.json` (84 records, UTF-8 BOM,
  one non-ISO country `Egypt` → `EG`); cleanup proposals verified
  (5 renames; `DQC-KSA` correctly skipped because `DQC-SA` exists).

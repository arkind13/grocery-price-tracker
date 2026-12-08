# grocery-price-tracker v2 — local shops vs Woolworths

One Google Sheet, one Telegram bot, one list. This project compares the
prices of five local Mt Druitt shops — four that post deals on
Facebook (two halal butcheries, two fruit & veg stores) plus Nazar
Butchery, whose full catalogue lives on its own website — against
Woolworths for **mutton, chicken, fruits & vegetables** — and tells
you, in under 10 seconds, where to buy.

Everything that made v1 slow (Coles/Aldi tracking, auto-keywords,
queues, ledgers, resolve sessions, 30-minute agent investigations) was
deleted in the v2 rebuild. What remains is measured: **price lookup
5s · live search 17s · batch correction 5s · list 4.5s · Wednesday run
14s** — all inside their hard budgets.

## The 9 commands

| Command | What it does | Budget |
|---------|--------------|--------|
| `<item>` / "price of X" | Sheet-only lookup: Woolworths display price (5% team discount + home-brand extra) + every local shop's price + 🏆 winner. Meat lookups also carry the non-halal Woolworths twin line | ≤10s |
| `live <item>` | Direct web search Woolworths + Coles + Aldi (Amazon future). ≤3 prices per store. PRICES ONLY — never adds items, never codes. Sheet row shown as a side note if tracked | ≤20s |
| `list` | The ONE list: local items whose Woolworths side is blank (no price + no keyword). Fresh from the sheet, every entry coded | ≤5s |
| `specials` | Per-shop (2026-09-12): bare "what's on special" asks WHICH SHOP first — Woolworths (`specials`), Aldi (`aldi-specials --force --no-telegram`, print-only on demand), or local shops (`specials --store local`, read-only from Local_Deals) | ≤10s |
| `batch <codes+verdicts>` | ONE call: `ABC done; DEF gone; GHI rename halal lamb shoulder; JKL remove; MNO ignore`. Per-code replies. The agent never pre-investigates | ≤10s |
| `ignored` | Reveals the hidden ignore list | ≤10s |
| `wednesday` | THE weekly run: Woolworths.docx → overwrite prices; specials docx → deal rates; parity check; specials message (topic 206) + the ONE list (topic 208). `--specials-only` skips the main pass | ≤30s |
| `local-deals …` | Local-shop machinery: twice-daily AUTO-INGESTING sweep (vision + merge + parity + ONE digest per window), watch-folder inbox ingest (image→vision / text→parser), open-question flow (undated boards / shop-less drops), Dunya + Nazar site syncs (`--dunya-site` / `--nazar-site`), expire sweep, set-permanent/special, resolve-shop | — |

Scheduled alongside these: `aldi-specials` (cron `8 * * * *`, self-gated
to Wed/Sat 05:xx–10:xx Sydney, once per confirmed date) — posts the
whole day's Aldi Special Buys drop, theme-grouped, to the specials
topic (206); and `wednesday-reminder` (cron `9 * * * *`, self-gated to
Wednesday 05:xx–10:xx Sydney, once per ISO week) — posts the
Woolworths sync reminder to the weekly-lists topic (208): the paste
instructions, the items still missing a Woolworths price, and a
read-only row-parity verdict. Rebuilt 2026-09-24 (the v1
telegram_gateway job's crontab entry was lost in the move to
container crons — the reminder silently stopped). Both jobs share the
delivery-truth discipline (`core/telegram_send.py`, user ruling
2026-09-24): a date/week is marked sent ONLY on a Telegram-ok
receipt; TRANSIENT failures (network, flood-wait, 5xx) retry hourly
inside the morning window; PERMANENT failures (bad token, bot kicked,
topic gone, text too long) stop retrying immediately with the reason
recorded in the state and the timestamped cron log — "fired on VPS
but never sent" is no longer a possible silent state.

## The zero-step local flow (2026-09-11)

You save a shop's images into one folder; everything else happens
without you:

- **Sweep path**: the 05:00/15:00 detector downloads every new FB post
  itself (text-first, vision on the post's own images), ingests it
  (one vision call per post, all its images together), merges per
  shop (newest post's price wins), and posts ONE combined digest to
  the local-deals topic: per shop — items, prices, `min order …`
  pack terms, per-item validity, standout comparisons vs
  Woolworths, and any QUESTIONS (final prices only — user answer
  2026-09-11). Detector messages never say "done" and never ask you
  to save anything. A post is reported the FIRST time the sweep
  SEES it, even when it was posted before the previous alert
  (2026-09-24 re-rule: the old between-alerts cutoff buried forever
  any post a partial logged-out render failed to surface — the
  missed-Saturday class; only posts older than 30 days stay
  silent, and the reported-posts log is the dedupe).
- **Instant path**: the PC watch-folder daemon
  (`tools/inbox_watcher.py`, auto-started at logon by
  `tools/install_inbox_watcher.ps1` — scheduled task with a
  Startup-folder fallback) watches `Desktop\shop-posts` —
  the four shop subfolders (Dunya / Merjan / Fruitopia / Abu Salim)
  are created for you; drop images/text into one and the digest
  arrives within minutes. A burst of files forms ONE post (90s settle window); the
  same file twice = one ingest (sha256 dedupe); network down = files
  queue until the push succeeds (60s retry); single-instance lock —
  never two writers. **Video posts** (the FB post plays a video) can
  never be auto-read — save a SCREENSHOT of the video frame that
  shows the price, or the post's text, into the shop's subfolder
  (the sweep's digest says so itself when it hits one).
- **Retention** (no image buildup): processed images auto-delete
  after 14 days on ALL three stores — the desktop `.sent\` folders,
  the VPS inbox code folders, and the sweep's downloaded post
  images. The data lives on the sheet + post log; images are only
  inputs. Pending needs_date evidence survives until its question is
  answered.
- **Questions** (the only thing you ever answer, repeated in every
  digest until answered): an undated board asks *reply with the date,
  or 'open' to leave it undated* (the set-date path re-stamps the
  sheet); a shop-less `AUTO…` drop asks *which shop?* —
  `local-deals --resolve-shop <CODE> <shop>` completes the ingest.
  Unreadable images write NOTHING and ask for a clearer version
  (never guesses); notice posts record as zero-item.
- **Ingest hardening (the three 2026-09-11 defects)**: /kg pack deals
  carry their terms in the shop's Comments segment (`[MER] multi buy
  3kg for $32.99`); row reuse is plural-folded token matching that
  ignores unit markers and the source-based halal prefix (`Halal
  Sliced Lamb Neck /kg` reuses the existing `Halal Lamb Necks /kg`
  row + Item_Code; a 5kg pack and a /kg row stay separate BY
  DESIGN); comment merges are idempotent, strip-then-append per shop
  (no `[MER] [MER]`, untagged segments never crash). **Min-buy kg
  bundles ("2kg for $21.99") live on their OWN pack rows (user
  directive 2026-09-27, superseding the 2026-09-11 per-kg-cell
  ruling): 'Halal Thigh Fillet – (2kg) /ea' carries the BUNDLE total
  in the special cell, the /kg row stays clean, and lookups
  normalise on the fly — 'Merjan $21.99 / 2kg pack = $10.99/kg
  (special) · min order 2kg for $21.99'.**
- **Pack-deal armour (2026-09-27, the recurring Merjan min-buy
  defect — open-fix #0 closed)**: the weekend boards print the
  minimum purchase BEFORE the item ("2KG THIGH FILLET $21.99" =
  $21.99 for the whole 2kg), and the SAME board flipped between
  correct and pack-total-as-per-kg parses between runs (model
  variance, observed live twice in one day). The pipeline now owns
  the arithmetic in code, not model mood: (1) vision calls run at
  temperature 0; (2) a deterministic pack-guard
  (`extractors.deal_text.normalise_pack_deals`) re-derives bundle
  semantics from the verbatim tile text on BOTH paths (image boards
  and text posts) — quantity-prefix weights, "min Nkg", "Nkg/N for
  $X", counted plurals ("2 STEAMER CHICKENS"), while explicit
  per-kg lines, bird-size specs ("Whole Chicken min 1.9kg") and
  numbered names ("4 STAR BEEF") stay untouched; (3) a transcription
  re-read (`verify_board_parse`) has the model only COPY every price
  line and code judge — a quantity the first pass dropped is
  recovered and the digest line carries a ⚠; (4) `_to_vision_deal`
  is schema-aware (the 2026-09-27 wiring bug: vision deals forced
  through the text branch lost their multibuy classification);
  (5) pack-word bulk deals ('bucket') downgrade to single instead of
  vanishing; (6) every model payload is logged to
  `data/diagnostics/vision_payloads` (last 50) so the next incident
  has evidence. Pinned in `tests/test_pack_guard.py` on the real
  boards; `tools/replay_boards.py` replays every surviving board
  through the pipeline (read-only).
- **Bundle ROWS + honest comparisons (user directives 2026-09-27,
  superseding the 2026-09-11 per-kg-cell ruling)**: min-buy bundles
  get their OWN sheet rows — kg bundles as `Item – (2kg) /ea` with
  the BUNDLE total in the special cell, counted bundles
  ("2 steamer chickens for $11.99") as `Item – (2 pack) /ea` — the
  plain /kg and /ea rows stay clean, and re-ingests reuse the same
  row no matter the board wording ('2KG', '2 KG', 'qty mid-line',
  'MIN 2kg', '2 PACK', 'N FOR $X'), shop, or week
  (`tests/test_bulk_no_duplicates.py`; the canonical key and the
  reuse matcher both carry '2kg'/'2pack' identity tokens). PERMANENT
  site columns keep the divided rate on the plain row (§18/A1 — site
  syncs never create pack rows). The compare reply tells the whole
  story (`tests/test_compare_matrix.py`, 50-item battery): every
  shop's quote INCLUDING sibling rows under variant names (family
  pooling), bundle lines show their maths + '· bulk' + the shop's
  'reg' anchor, identical lines collapse, and the 🏆 winner carries
  its minimum order — 'Best local: $10.99/kg (min 2kg order) —
  Merjan' — with rate ties preferring the smaller minimum; the
  [CODE] footer cites the row that answered the price.

## How the FB extraction works (and why the manual phase existed)

The sweep's Facebook fetch is two modules: `extractors/fb_flyer_fetch.py`
(the `STORES` list + the Scrape.do render) and
`extractors/fb_timeline_fetch.py` (post text + images out of the
render). What actually runs for each of the four shops:

- **Scrape.do renders the shop's PUBLIC Facebook page, logged out**
  (photos tab primary, root page fallback; the last-3 posts per shop
  are in scope; ≤40 render credits per run, shared with the Dunya
  catalogue). Direct scraping was ruled out early: Facebook blocks
  headless browsers and non-browser TLS outright (the same wall the
  Woolworths cookie investigation hit), and the logged-out timeline
  render exposes only the NEWEST post — two independent renders
  (plain + scrolled) on 2026-09-06 proved scrolling never surfaces
  older stories.
- **Text-first, vision second**: the render embeds each post as Comet
  JSON — post id, creation time, message text, and the post's own
  image urls. Post TEXT is parsed first (`extractors/deal_text.py`);
  vision runs only for image-only posts (one call, max 4 images, on
  the post's own images). The validity grammar accepts ordinal
  suffixes, abbreviated months and "of"-phrasings ("valid for 22nd
  and 23rd Sep" → ends 23 Sep; "23rd of October"; pinned on the
  2026-09-22 FRU2209260507 incident, when the strict full-month-only
  grammar asked the user a question the post text had already
  answered), and a date-less post that says "weekend" (e.g. "Weekend
  Special") ends on the coming Sunday — explicit dates always win
  (user directive 2026-09-22). Caption prices with a lead-in and a
  condition ("Beef Sirloin - only $24.99 per kg when you buy the
  whole slab!") parse since 2026-09-13: the condition becomes the
  deal's terms (sheet Comments segment → the compare message's
  note). A video post has NO image urls, so a caption that parses to
  nothing records as "notice only" with a screenshot hint. Signed
  CDN urls are downloaded EXACTLY as captured — any param mutation
  → 403.
- **Optional logged-in route** (user-approved 2026-09-06): the user's
  own FB session pair (`FB_COOKIE_C_USER` + `FB_COOKIE_XS` — .env
  secrets, set by the user, never logged/committed) unlocks older
  posts; auto mode tries it first and falls back gracefully to the
  logged-out render.

**Why there was a manual "save the images" phase:** the failed first
build (2026-09-05) only DETECTED new FB posts — every post triggered
a "save the image into the inbox folder" round trip for the user, and
the ingest itself was fragile on top (the 2026-09-11 morning Merjan
board took 45+ minutes of manual rescue: duplicate rows, doubled
comments, wrong pack-deal maths). The 2026-09-11 zero-step redesign
retired that detector wording entirely — the sweep now auto-ingests
every new post, and the watch-folder (`Desktop\shop-posts`) is the
only manual path left, needing no commands either. The post-mortem
and the three ingest defects (ID-1/2/3) live in
`old md/auto-ingest-spec.md`.

### Category blocks (user setup, 2026-09-12)

Both tabs carry a **Category** column (Products_Master col B is the
source of truth; the Local_Deals Category column mirrors it) and the
rows are arranged in blocks, in this exact order: chicken, goat,
lamb, beef, misc - butchery (spices etc), unclassified - butchery,
vegetables, fruits, unclassified - f&v, Non food. Blank-category
rows (the Nazar review set) always sort below every block. The
Wednesday run **resorts BOTH tabs into these blocks every time**
(paired by Item_Code): rows added during the week are auto-filed by
the name classifier, and any category the user edits manually wins
on the next run. The old mid-tab-insert hard alert is retired —
order drift is fixed by the resort; only a true code mutation still
aborts with the verbatim alert. One-time setup + review verdicts:
`local-deals --setup-categories` and
`local-deals --set-category CODE=CATEGORY …`.

### Nazar — the site-only shop (2026-09-12)

Nazar Butchery (nazarbutchery.com.au) has NO Facebook board and NO
specials — its WooCommerce site lists every everyday price. It gets
ONE `Nazar perm` column (no special column; `--set-special nazar` is
rejected), sits in `TAB_COLUMNS` before Comments, and syncs with
`local-deals --nazar-site` (direct fetch — the site answers plain
requests, Scrape.do only as fallback). The catalogue walk REUSES
every row whose item already exists via the STRICT unit-aware matcher
(`_site_reuse_match`: identity tokens equal-or-species-contained,
unit kinds must agree, pack sizes stay separate — the FB-ingest
matcher is too loose for a 152-item walk and would e.g. land
'Seekh Kebab (lamb mince…)' on the lamb mince row). A new row is
appended + master-mirrored ONLY when the item is 100% not found.
Per-100g deli prices are converted to the per-kg rate with the basis
in the Comments note. The tab layout is DERIVED everywhere
(`grid_range()`, `ensure_shop_columns()` self-heal) — never pin a
column letter again.

### Adding a fifth FB shop

Yes — the fetcher handles any PUBLIC Facebook page, and each of the
current four was onboarded with the same one-store-at-a-time checklist
(Fruitopia first, end-to-end confirmed, then the rest). It is a small
project, not a config flip, because the shops are pinned in several
regression-tested places:

1. `extractors/fb_flyer_fetch.py` → `STORES`: key, name, fb_page_id,
   kind (`butchery` / `fruits`), 3-letter code. Text-post boards need
   nothing else; image-only boards go through the vision chain.
2. `core/local_deals.py` → `TAB_COLUMNS` (a `<shop>_perm` +
   `<shop>_sp` column pair), `SHOP_TAGS` + the comment-tag regex,
   `SHORT_SHOP_NAMES`, the domain-gate kind sets, and a one-time sheet
   migration adding the two columns (row parity is untouched: rows
   are items, not shops). A butchery-kind shop's items auto-carry the
   `halal` prefix; a fruit-shop's never do.
3. `tools/inbox_watcher.py` → `SHOP_SUBFOLDERS` (the watch-folder
   subfolder auto-created for the shop).
4. Every behavior above is pinned by tests — the suite stays fully
   green (v2 rule).

Cost note: each store adds Scrape.do renders to every sweep window;
the Coles extractor's Scrape.do cap is a ROLLING-WINDOW cap since
2026-11-05 (ledger #27, 120 HTTP attempts per rolling hour — was 40 per
process run, which permanently darkened Coles in the long-running
skills-api server after 2 days). The Dunya flyer fetcher keeps its own
separate cap counter.

## The sheet

- **Products_Master** (13 cols, Woolworths-only): name, category, size,
  WW price (D), brand, last-updated, **WW keyword (G — the sync key,
  filled only by you)**, specials terms, rewards, aliases, sub-category,
  Item_Code, preferred.
- **Local_Deals** (12 cols): product + per-shop permanent/special price
  columns with validity stamps + comments + **Item_Code** — the parity
  key pairing it to master. Nazar has a permanent column only (no
  specials on its site).
- **Archive** tab: every row retired in the v2 migration, full copy.
  Plus untouched `User_Shopping_Lists` and `Price_History`.

## The row-parity model (the core invariant)

Both tabs carry the SAME item set, always — and, since the 2026-09-12
user ruling, they match ROW-FOR-ROW: same row count, same item at the
same row number, no blank lines. The Local_Deals tab is header + item
rows only (the old "Prices valid until" stamp row and the
BUTCHERY/FRUITS section titles are retired; per-cell ` (till …)`
stamps are the only validity display). A local-only item has a
master row with blank price + blank keyword and appears on the ONE
list. You fill the price + keyword in the sheet, say `done` (verify
only), and it leaves the list. If Woolies doesn't stock it, say `gone`
→ `GONE` written to the price cell, item leaves the list, row survives.
A Wool-only item's local line stays on the tab (name only, no prices)
so the row numbers keep matching. Inserts mirror on both tabs; a row
inserted in the MIDDLE is auto-repaired by Wednesday's sync (moved to
that tab's bottom); a break that isn't a single-row insert
(deletion/reorder) hard-alerts. Bottom-appends are auto-mirrored by
the next sync.

## Halal rules

Local butchery items are named `halal xxx` — the name prefix IS the
halal marker (fruit-shop items never carry it). Plain and halal meat
rows are always separate: local "beef mince" never matches Woolworths
"beef mince"; only "halal beef mince" pairs. Meat lookups show the
three-way answer (Woolworths non-halal vs local butcher vs Woolworths
halal) with local prices ALWAYS on the halal side.

## Search semantics (fixed, no surprises)

Sheet miss → answer from Local_Deals ("missing list [code]") or
"not tracked". Live search happens ONLY when you type `live` — on
every other phrasing, including "compare halal vs non halal X", the
sheet answer is relayed verbatim and the agent never touches the web
(user directive 2026-09-12: sheet-first, absolute). No classifier,
no fallback, no investigation.

**Lookup matching (hardened in the 2026-09-11/12 convergence loop —
2,000+ checks across three verification cycles):**

- The reply's `[code]` header always cites the row the query actually
  MATCHED — best token match, never "first row in sheet order" (the
  butchery sort exposed that accident class; `lamb necks` cites
  [YCQ], not the fillet row).
- Realistic forms just work: NL price fillers are stripped ("price
  of goat curry" → "goat curry", "how much is …" too); plurals,
  singulars, typos and even double-plural stress forms fold to the
  same stem ("Cauliflowers", "Choko" on "Chokos", "Tomatos" on
  "Tomatoes", "Strawberrie"); word order never matters.
- Naming the Woolworths product itself ("Woolworths Beef Mince 500g",
  brand word present) answers that row's own tracked price — never a
  locals dump. Generic brandless plain-meat names stay halal-scoped.
- The halal keyword gates the butcher search BY DESIGN (user ruling
  2026-09-11): bare protein queries answer Woolworths-scope; the
  halal cluster + missing-list answer is what "halal …" queries get.
- When nothing matches, the last-resort locals pool answers WITHOUT
  a code — never a false "missing list [XJA]" header on unrelated
  rows.

## Wednesday

> **PAUSED (Woolworths leg only, since 2026-12-08 — user order during
> Woolworths' December 2026 cyber-attack shutdown & security review):**
> - Laptop 5am task (`laptop/run-ww-then-coles.bat`): Woolworths walk
>   (`core/ww_catalogue_walk.py`) commented out; the Coles specials sweep
>   right below it still runs normally at 5am.
> - VPS `ubuntu` crontab (pre-pause backup at
>   `/home/ubuntu/scripts/crontab.backup-20261208-pre-ww-pause`): the 4
>   Woolworths-related Wednesday lines are commented with
>   `# PAUSED 2026-12-08` — `ww-check` (missed-run alarm),
>   `digest?kind=multibuy` (hits WW Buy More Save More), `trolley/cron`
>   (live-searches WW via sidecar), and `wednesday-reminder --scan`
>   (manual WW docx nudge). ALDI walk, ALDI specials, Coles specials,
>   Amazon re-check, local deals and mall deals stay active.
> - To resume once Woolworths confirms cleanup is done: uncomment the
>   `ww_catalogue_walk.py` line in `laptop/run-ww-then-coles.bat` and
>   uncomment the 4 `# PAUSED 2026-12-08` lines in the VPS crontab (or
>   revamp `core/ww_catalogue_walk.py` first if WW tightens backend
>   protection).

Paste your Woolworths list + specials into the two .docx files, run
`wednesday`, get: prices overwritten, specials posted (topic 206), the
ONE coded list (topic 208), a parity line. 14s measured. No pause, no
reminders, no ceremony.

The 5am laptop task (`laptop/run-ww-then-coles.bat`) then walks BOTH
catalogues: Woolworths (~1h, no browser) and the whole Coles site via a
supervised real-Chrome walker
(`core/coles_catalogue_walk.py` + `core/coles_walk_supervised.py`,
resume state in `data/coles-catalogue/state.json`, incremental uploads
as it goes). **Liquorland and Tobacco are EXCLUDED completely** (user
rulings 2026-11-04): those department subtrees never walk, never upload,
and their absence from the full-walk feed makes the server's delist
ladder drop existing liquor/tobacco rows from the catalogue.

### Coles since 2026-11-05 — SPECIALS-ONLY weekly; full walk RETIRED

User ruling 2026-11-05: "not worth 2 days of trying every week to get
the whole catalogue." The Wednesday 5am task runs the WW walk + a
Coles **specials-only sweep** (`coles_catalogue_walk.py
--specials-only`, ~30-45 min: the /on-special shelf, uploaded
immediately). If the sweep is robot-blocked it reports and gives up —
nobody is pestered.

- The Coles **catalogue** (all banked aisles incl. 2026-11-04/05's 669)
  stays live on the site; prices for items the user actually searches
  are fetched fresh on the first live search of each catalogue week
  (the results cache hard-expires every Wednesday by design).
- **Liquorland and Tobacco are excluded** (user rulings 2026-11-04).
- The full-walk machinery (supervisor, cookie protocol, park-storm
  alarm, midnight carry-over) is RETIRED-but-working code — kept for a
  rare manual full refresh (`core/coles_walk_supervised.py`), not part
  of any weekly schedule. The 2026-11-04 "reply coles" cookie protocol
  (2 fails → Telegram ask → open Coles → reply coles → quit Chrome →
  `core/coles_refresh_cookie.py` borrows + verifies → auto-resume) only
  fires if a supervised full walk is ever run again.

## Backups — and the canary

`tools/sheet_backup.py` writes a full JSON snapshot (every tab,
verified by read-back). Copies live LOCAL + on the VPS, refreshed by a
**03:17 daily cron that doubles as the health canary**: if the Google
API access or the sheet breaks, that cron fails the next morning.
Google Drive cloud copies are impossible for the service account
(zero quota) — the local + VPS JSON pair is the backup.

## ⚠️ CRITICAL INFRASTRUCTURE — never delete/archive/pause

- **GCP project `grocerypriceapp-488202`** — hosts the service account
  that is the ONLY reader/writer of the sheet. Deleting it killed all
  access within seconds once (restored via Google's 30-day window).
- **GitHub repos** `arkind13/grocery-price-tracker` +
  `arkind13/AI-Development-Environment` (archiving blocks pushes).
- **VPS `myvps`** + the 03:17 backup cron.

## Development

- Anaconda python (`anaconda3/python.exe`) — the default python3.13
  lacks curl_cffi.
- Tests: `anaconda3/python.exe -m pytest tests/ -q` → **835 passed,
  1 skipped** (the skip needs the VPS container's `/app/pylibs`).
  Every behavioral rule has a pinned regression test; the
  suite must stay fully green (no xfails). Clock-dependent ingest
  fixtures freeze `core.sydney_time.sydney_today` — patch the SOURCE
  module, never `ld.sydney_today` (ingest re-imports it locally).
- `tests/test_py311_syntax.py` guards every `core/` + `tools/` file
  against py3.12-only syntax (PEP 701 f-strings) — the VPS container
  runs Python 3.11 and a container-breaking syntax once shipped.
- Verification tooling: `tools/item_audit.py` (semantic sweep ·
  `--matrix --round N` — every item × every message format with
  round-invented variants · `--exec` — real CLI runs) +
  `tools/parity_audit.py`. The 2026-09-11/12 convergence loop (fix →
  check → fix, no user stops) ran three cycles over 2,000+ checks to
  a clean exit: evidence in `data/test_logs/cycle-2/` and
  `cycle-3/`, standing mechanism in `convergence-loop.md`, open
  items in `data/test_logs/open-fix-list.md`.

## Future projects (in order, each a fresh session)

1. **Amazon live search** — non-food items only.
2. **Weekly catalogue digest** — target the Coles/Woolworths catalogues
   directly and post the special items as one Telegram message.
3. **Longer arc** — location-aware specials ("oranges on special at
   Fruit World, 2 steps from Woolworths"): Google Places proximity +
   shop-site scrapes + LLM phrasing, all VPS-side.

## History

Everything from v1 (the full-complexity system), the 2026-09 quality
campaign (22 defects found & fixed), the v2 rebuild artifacts, and
the 2026-09-11/12 convergence-loop run documents live in `old md/`.
The living docs are only: this README, `PROJECT-MAP.md`,
`architecture-spec.md`, and `convergence-loop.md` (the standing
re-verification mechanism).

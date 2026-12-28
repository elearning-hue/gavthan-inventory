# memory.md — project working log

Single running log for this repo: requirements, enhancements, TODOs, actions
taken, decisions, open questions.

**Protocol:** read this file at the START of every conversation. Update it at
the END, in the same commit as the code change. Newest activity at the top of
each section.

---

## Repo facts (stable context)

- This repo = **Inventory + Ledger app** (`gavthan_inventory`), single file
  `index.html`. React 18 UMD + htm, no build step. Deployed GitHub Pages +
  Vercel (`gavthan-inventory.vercel.app`).
- Separate repo = **Gavthan billing app** (order taking, bill settlement).
  Not in this workspace.
- **Both apps share ONE Supabase database.**
- Working branch: `spatial-ui-design`. Main branch: `main`.
- Companion docs: `inn.md` (UI spec for Android port), `android-sync.md`
  (web→Capacitor change log), `settle-flag-spec.md` (settled-only totals,
  functional spec + test vectors), `supabase-rls.sql` (drafted, NOT applied),
  `supabase-stock-sync.sql` (R1 draft, NOT applied).

### Known DB tables (as used by this app)
| Table | Purpose | Key columns seen |
|---|---|---|
| `mh_ledger` | cashbook | entry_type (income/expense), amount, category, note, entry_date, mode, source, ref, created_by, settled, reversed |
| `mh_inventory_items` | stock catalogue | name, category, unit, qty, reorder_level, cost_price, supplier_id, active, created_by |
| `mh_stock_moves` | stock audit trail | item_id, move_type (in/out/waste/adjust), qty, unit_cost, note, move_date, created_by |
| `mh_customers` | bills from billing app | status ("settled"), items (JSON), bill_no, name, phone, added_by, date, discount_on, discount_pct, adjustment_on, adjustment |
| `mh_users` | staff profiles | email, display_name, role (admin/staff), active |
| ~~`mh_parties`~~ | suppliers — **being dropped**, web refs removed 2026-07-08, android still TODO (see `drop-mh-parties.md`) | id, name, type |

Bill settled test: `status === "settled"`.
Bill line items: `mh_customers.items` is a **JSON array/string**, elements
have `price` and `qty`. No stable menu-item id confirmed from this repo.

---

## OPEN REQUIREMENTS

### R1 — Cross-app real-time inventory sync + item mapping  `[NEW, not started]`
Auto-deduct stock in Inventory app when a bill is settled in Gavthan billing
app.

**Cutoff date: `2026-07-08`.** Orders on/after cutoff trigger movement.
Orders before cutoff are historical — never retro-trigger.

- Trigger: bill settlement in billing app (`mh_customers.status -> "settled"`).
- Target categories only: **Starter, Cold Drinks, Water, Cigarette**.
- Action: write an outgoing `mh_stock_moves` row (`move_type:"out"`) and
  decrement `mh_inventory_items.qty`.
- Mapping: link billing menu item -> inventory stock item
  (e.g. "Aquafina 1L" -> "Water Bottle 1L"), with conversion ratio
  (e.g. 1 pack = 20 units).
- Proposed table: `category_item_mappings` (gavthan_item_id ->
  inventory_item_id + ratio).
- Unmapped item must NOT fail silently — needs confirmation/fallback prompt
  or a pending-mapping queue surfaced in UI.
- Audit: tie every deduction to the settled `order_id`/bill id for
  reconciliation.

**DECIDED 2026-07-08 — architecture: billing app initiates, DB executes.**
Not a pure DB trigger, not raw client writes. Split:
- Billing app, on settle: resolve bill lines via mapping table; if an item in
  a target category is unmapped, **prompt the user** (map now / skip once);
  then call ONE Postgres RPC with bill_id + resolved lines.
- RPC does everything in a single transaction: insert `mh_stock_moves` rows,
  decrement `qty` atomically (`qty = qty - x` — never client read-then-write),
  insert deduction-audit row keyed to bill_id.
- Unique constraint on (bill_id, item_id) in the audit table = re-settle or
  double-tap cannot double-deduct.

Rationale: a pure DB trigger cannot prompt a human, so on an unmapped item it
must either skip silently (inventory drifts — the exact failure requirement 2
forbids) or raise and block bill settlement (unacceptable at service time).
The user is present at settle, so that is the right moment to ask. But raw
client-side table writes would repeat this repo's existing A-P0-2 lost-update
race and A-P1-1 partial-write drift, hence the single atomic RPC.

**Safety net:** bills settled outside that path (direct DB edit, a future
client) deduct nothing. Add a reconcile view listing settled bills with no
deduction record — reuse the existing "Reconcile bills" pattern already used
for ledger sales import.

**Blockers RESOLVED 2026-07-08 (answers from user):**
1. Bill lines carry **menu names only** — no stable menu item id. Mapping
   keys on normalized name (`mh_norm`: lowercase, trim, collapse whitespace).
2. A bill **never** holds the same menu item as two separate lines.
3. Billing app **does not touch stock** today — no double-deduction risk.
4. **Always read categories from `mh_categories`** — never hardcode names.
   Implemented as a `deducts_stock boolean` flag on that table, so the
   "Cold Drinks" vs "Cold Drink" string problem disappears permanently.

**Design catch:** two different menu names can map to the SAME inventory item
("Aquafina 1L" and "Bisleri 1L" -> "Water Bottle 1L"), so one bill can hit one
inventory item twice. Idempotency key is therefore
**(bill_id, menu_name_norm)**, NOT (bill_id, inventory_item_id) — the latter
would wrongly reject the second legitimate line.

**Schema + RPC drafted:** `supabase-stock-sync.sql` (NOT applied yet).
Contains: `mh_categories.deducts_stock` flag, `mh_item_map` (menu name ->
inventory item + `qty_per_unit` ratio), `mh_stock_sync_log` (audit, unique on
bill+menu name), `mh_preview_bill_stock(bill_id)` (read-only resolve, drives
the unmapped prompt), `mh_apply_bill_stock(bill_id)` (atomic + idempotent
apply, cutoff 2026-07-08 enforced inside, `qty = qty - x` decrement),
`mh_stock_sync_pending` view (settled bills that never synced), plus RLS.

**Still to verify before running:** actual column names of `mh_categories`
(assumed `id`, `name`) and that `mh_customers.items` elements expose `name`,
`qty`, and `category` keys.

**Hard constraint — do NOT reuse the current client-side stock update
pattern.** Existing `MoveSheet` does a read-modify-write on `qty` from a
stale snapshot (known P0 lost-update race, logged below as A-P0-1). The sync
must use an atomic DB-side increment (`qty = qty - x`) inside a transaction,
or derive qty from the sum of `mh_stock_moves`.

---

## TODO BACKLOG (from pre-launch audit, not yet done)

| id | Sev | Item |
|---|---|---|
| A-P0-1 | Critical | Apply `supabase-rls.sql`. All authorization is currently client-side only — any signed-in user can forge `created_by`, run admin-only imports, or delete rows via the API. Deactivated users keep write access. **Launch blocker.** |
| A-P0-2 | Critical | Stock qty update is a client read-modify-write from a stale snapshot -> lost updates when 2 staff move the same item. Needs atomic DB increment. |
| A-P1-1 | High | `MoveSheet` 3 writes are non-atomic (move insert -> qty update -> ledger insert). Partial failure corrupts; retry double-applies. |
| A-P1-2 | High | Sales-bill import dedupe is client-side only. Add unique index on `mh_ledger (source, ref)`. |
| A-P1-3 | High | Excel import inserts in batches of 200 with no rollback; partial failure leaves partial import, retry duplicates. |
| A-P1-4 | High | "Set to" (adjust) accepts blank/negative qty -> silently zeroes or negatives stock. |
| A-P1-5 | High | `mh_users` fetch error silently demotes admin to staff (reads `data`, ignores `error`). |
| A-P1-6 | High | Sheet scrim/Escape dismiss during an in-flight save abandons the write with no warning. |
| A-P1-7 | High | Bump `xlsx@0.18.5` (prototype-pollution + ReDoS CVEs) to >= 0.20.2. |
| A-P2-x | Medium | `num()` turns "1,000" into 0; `parseDate` rolls over invalid dates; Excel "user" column regex matches customer Name; negative stock allowed; settle double-tap race; float equality in reconcile; silent realtime disconnect; blank date -> raw Postgres error; huge amounts overflow columns. |

### DB migrations pending
- [ ] `mh_ledger.settled_by text` and `mh_ledger.imported_by text` —
      **required** by flexible staff attribution. Without them the settle
      write fails / the credited staff never persists.
      ```sql
      ALTER TABLE mh_ledger ADD COLUMN IF NOT EXISTS settled_by  TEXT;
      ALTER TABLE mh_ledger ADD COLUMN IF NOT EXISTS imported_by TEXT;
      ```
- [ ] `mh_ledger.reversed boolean default false` — **required** by the
      shipped Reversal Entry feature. If missing, the reverse action's flag
      update silently no-ops and an entry can be reversed twice.
      ```sql
      ALTER TABLE mh_ledger ADD COLUMN IF NOT EXISTS reversed BOOLEAN NOT NULL DEFAULT FALSE;
      ```
- [ ] `mh_ledger.partially_settled boolean default false` — **required** by
      the shipped Partial Settlement feature. Without it the split still works
      and totals stay correct, but the "already split" guard doesn't persist,
      so the Partial payment action stays offered on an entry already split.
      ```sql
      ALTER TABLE mh_ledger ADD COLUMN IF NOT EXISTS partially_settled BOOLEAN NOT NULL DEFAULT FALSE;
      ```
- [ ] `supabase-rls.sql` policies (see A-P0-1).
- [ ] unique index `mh_ledger (source, ref) where ref is not null`.
- [ ] R1 mapping + deduction-audit tables (schema TBD, see blockers).

---

## ACTIONS TAKEN (newest first)

### 2026-12-28
- **Two looks, switchable.** The palette button in the header moves between
  the new look (`index.html`, the default) and the earlier one
  (`classic.html`, the page `main` had at `25ee6ff`). Saved per device in
  `localStorage` (`gh-look`). They are separate files because the markup
  differs, not only the CSS: **a business-logic change must go in both.**
  Classic got one fix, stock moves dated by `move_date`, so both agree.
- **Phone only (820px and below).** Ledger filters sit directly above the
  entries. Waiting on payment, Low or out and Stock sync are hidden when they
  have nothing to report (`.idle`). Stock sync comes right after the hero, and
  while hidden it opens from a button on Stock moves. Items are 46px rows,
  low ones first, eight until "Show all". Sync counts reload when the app
  returns to the front (all sizes).
- **Phone-first pass, graph toggle, move dates.**
  - Two taps within 400ms on the Ledger or Inventory tab show or hide that
    book's graphs. Remembered per device in `localStorage` (`gh-graphs`).
  - Stock moves are listed, charted and dated by `move_date`, the date the
    person picked. They used `created_at`, so a backdated move looked like
    today's. `created_at` is still written as the record of when it was typed.
  - The movement form opens on Used (was Purchase).
  - Hero "Full list" shows total received and spent, then each person's net
    (+ green, − red, highest first) with their received and spent beneath
    (`flowRows`, same settled rows as the tiles).
  - Import from Excel is hidden at 820px and below.
  - On phones: page title is screen-reader only, figures come before the
    graph, tiles and items are shorter, low stock and sync share a row.
- **Phone hero shortened, dark theme made neutral.** The phone hero showed one
  name per row and filled half the screen; the top three now sit side by side.
  Dark surfaces, text and lines are plain greys (were green-tinted), so green
  only appears where it means something. The meter hatch and drawer footer
  fade, the last two gradients, are flat now.
- **Contemporary redesign of every screen.** An earlier attempt the same day
  (`0379d3d`, a Paithani sari theme) was rejected as not contemporary enough
  and reverted. Do not bring back heritage or ornamental styling.
  - **Idea.** A board of flat colour blocks, each colour with one meaning:
    deep green `#1F6F54` = balance and actions, mint = in, coral = out,
    yellow = waiting. No borders, shadows or gradients on blocks.
  - **Type.** Mona Sans, ranked by its width axis. Marathi falls to Anek
    Devanagari. Tabular figures are off on purpose: Mona's have a slashed
    zero that read like code.
  - **Layout.** Top bar with the two books and the page's main action
    (`PrimaryAction` portals into `#primary-slot`). On phones the books and
    that action sit in a bottom bar. Filters are in the page head, above the
    figures they change. The ledger is grouped by day with day totals. Stock
    is a grid of blocks with a gauge; the notch is the reorder level. Every
    sheet is now a drawer on the right, or from below on a phone.
  - **Theme** follows the device until someone picks one (was: always dark).
- **Cash in hand now uses the same rows as "Taken in"** (`settledEntries`,
  was `shown`). It sits next to that figure now, and used to read zero as
  soon as the list was narrowed to unsettled entries.
- Queries, writes and SQL unchanged.
- Checked on stubbed data: 1440, 1024 and 375 wide, light and dark, Marathi,
  sign-in, empty, offline and the drawers. No app console errors. Not
  checked: live Supabase data, a real phone, Stock sync with real mappings.

### 2026-12-14
- **Ported the ledger / inventory business logic the Android app had and the
  web app did not** (source: `elearning-hue/inventory_android_app`, HEAD
  `e3a441b`). Six features, all in `index.html`:
  1. **Split an entry across collectors.** One settled income entry, two or
     more people who each took part of it. Posts one settled
     `source="split"` income child per share (`ref` = parent id,
     `settled_by` = that collector) on the parent's own date. The shares
     must add up to the parent exactly — the parent stops counting the
     moment the first child lands, so a short split would quietly rewrite
     the day's takings. Admin only (it credits other people).
  2. **Split parents drop out of every total.** `splitParentIds` is derived
     from the children's `ref`, so the parent row is never mutated;
     `countsEntry` excludes it, exactly like a reversed row. The row stays
     visible, dimmed, marked "split — shares count instead".
     Partial payment and reversal are refused on a split parent (both would
     post against money it no longer carries) — undo the split first.
  3. **Undo split**: hard-deletes `ref=<parent> AND source="split"`, which
     is why the parent is never rewritten in the first place.
  4. **Admin edit of description + category** on an existing entry. Wording
     and category only: a wrong amount or date is still corrected by
     reversing, so the original stays on the record.
  5. **Cash in hand** report (button on the Net tile): settled income per
     collector under whatever filter is in force.
  6. **Who owes** report (button on the Unsettled tile): unsettled income
     grouped by customer, bill rows matched back through `ref` for the name,
     bill number and phone, with a `wa.me` reminder link where a phone is
     known. `billRows` now carries `phone` for this.
  7. **Stock take** (Items card header): count the whole shelf in one pass;
     every row that differs from the book posts one `adjust` move. Rows left
     alone write nothing.
- **`recordStockMove(item, {...})` extracted** as the single stock writer —
  `MoveSheet` and the new stock take both call it, so "adjust sets the
  quantity and logs the size of the correction" is defined once.
- Checked against stubbed fixtures in the browser (no console errors): cash
  in hand total matched the Taken-in tile, Who owes matched the pending
  figure, a 1,500 + 2,500 split posted two correct children, a stock take of
  two items wrote `adjust` moves of 2.5 and 3 and set the quantities to the
  counted figures, and an ordinary purchase move still wrote through the
  shared writer. Mobile (375) layout of the split sheet checked too.
- Not ported (not ledger/inventory logic): phone-number sign-in and the
  Android low-stock notifications.

### 2026-12-01 (later)
- **Inventory “View all” now pages the stock-move history by month.**
  Was: one sheet dumping every move already loaded in the page window
  (capped by `mvLimit`, so older months were simply missing).
  Now: `MoveHistorySheet` queries one month straight from the server
  (`move_date` between the first and last of the month, ordered newest
  first, limit 2000) with Previous / Next buttons and a month dropdown,
  plus a per-month count and in/out totals.
  - Keyed on `move_date`, not `created_at`: both the app (MoveSheet) and
    the bill-sync RPC `mh_apply_bill_stock` always write it, so a move
    entered late still files under the day it happened.
  - Previous steps past the 24-month dropdown list, so an older book stays
    reachable; the month it lands on joins the list.
  - The Stock moves card on the page is unchanged (10 per page, chunked).
- **Month export in that sheet.** Icon-only download button sits beside the
  month picker (no label — the month next to it says what is exported) and
  writes `gavthan-stock-moves-YYYY-MM.xlsx` for the month on screen.
  `exportMoves` was pulled out into a shared `exportMoveRows(rows, items,
  tag)` used by both the card and the sheet, so the column set stays one
  definition. Disabled while a month is loading or empty.


### 2026-12-01
- **Whole web UI redesigned (unslop pass). Features, data flow and SQL are
  untouched; what changed is every size, colour, word and layout decision.**
  - **Direction.** Product: the cashbook and stock register of a village
    restaurant. Character: calm, exact, a little warm. World: the back office
    behind the kitchen pass, so the neutrals are warm greys, never blue.
    Moments: the cashflow chart and the stock shelf. Signature: the ledger
    rule (hairline over hairline) and the settle stamp.
  - **Layout.** The old 520px centred column is gone. The app is now a real
    desktop shell: a 264px sidebar (brand, the two books, the signed-in user)
    beside a 12-column content grid capped at 1560px. Under 900px the sidebar
    collapses into the tab row under the header, and the grid becomes one
    column. Module tabs and header still freeze on scroll.
  - **Ledger page.** Four figures across the top (taken in, paid out, net,
    unsettled), then the cashflow chart at 8 columns beside the filter panel
    at 4, then the ruled table full width with the kind switch, settle filter
    and export in its header.
  - **Cashflow chart.** Was two bar series side by side. Now mirrored around a
    zero rule: takings above, spend below, which is what a cashbook shows.
  - **Inventory page.** Stock value / low or out / movements on top, then "On
    the shelf" (ranked horizontal bars, each item's bar against a thin bar for
    its reorder level, red when at or under it) beside a smaller movement line
    chart and the sync card. Items and stock moves full width below.
    The shelf now ranks by what runs out next, not by what there is most of.
  - **Login.** Split screen: a sample ruled register on the left (code, not an
    image, and labelled a sample), the form on the right. Mobile shows the
    form alone.
  - **Type.** Instrument Sans for the interface, IBM Plex Mono for every
    figure, date and meta line, tabular throughout. Weights 400-600 only.
  - **Colour.** One warm neutral ramp, three text roles, the house green kept
    as the single accent. Dark is now the default theme; light is the same
    system on paper. Removed: glass blur, the green glow under the button, the
    pulsing live dot, colour shadows and every tinted chip.
  - **Icons and copy.** `CAT_EMOJI` deleted (categories read as plain text),
    the warning and chart emoji replaced with the line icons already in the
    file. Labels are sentence case, uppercase tracked labels are gone, short
    strings lost their full stops, and the few developer-facing strings were
    rewritten in product voice.
  - A preview harness with sample rows was used to check the signed-in screens
    locally; it is not committed.


### 2026-08-12
- **Stock sync never deducted anything — three real causes, all found by
  reading live data rather than guessing.**
  1. **Bill lines key the category as `cat`, not `category`.** Reading the
     wrong key gave null for every line, so nothing matched an armed
     category, and the view's EXISTS test then excluded the bill entirely.
     Signature of this bug: "0 bills not synced" AND "0 lines unmapped"
     showing at the same time. Fixed to `coalesce(cat, category)` in both
     SQL and client.
  2. **`mh_customers.id` is TEXT, not uuid.** RPC params and
     `mh_stock_sync_log.bill_id` declared uuid → `42883: operator does not
     exist: text = uuid`, so the functions wouldn't even compile. All bill-id
     types changed to text. `mh_inventory_items.id` / `mh_stock_moves.id`
     ARE uuid (their FKs were accepted) — left alone.
     Repair block added at the top of the SQL: `CREATE OR REPLACE` cannot
     change a parameter type, so the old uuid-signature functions must be
     dropped or both signatures coexist and calls stay ambiguous.
  3. **My own pending filter hid everything when no category was armed** —
     empty armed set meant no bill had a matching line, so all were
     classified inert. Now an empty armed set shows everything plus a
     banner.
  **Correction worth remembering:** I twice blamed category *naming*
  (singular vs plural). That was wrong — `"Cold Drinks"`/`"Water Bottle"`
  matched exactly all along. The user pushed back correctly; the fault was
  the `cat` key. Don't add fuzzy category matching.
### 2026-11-26 — Mapping driven by live mh_menu, keyed on stable menu id
Billing app HAS a menu table `mh_menu (id text, cat, name, price, available,
sort_order, image_data)`. Bill `items` lines carry that `id`. Reworked
stock-sync to be fully menu-driven, rename-proof, zero seeding:
- `mh_item_map` + `menu_item_id text` (nullable). Uniqueness split: id-maps
  unique on `menu_item_id where active`, legacy name-maps unique on
  `menu_name_norm where active and menu_item_id is null`.
- `mh_preview_bill_stock`: resolve each line via a lateral that matches
  `menu_item_id = line.id` FIRST, falls back to `mh_norm(name)`; id-match
  preferred so an id-map and a legacy name-map never both deduct. Reads line
  `id` from the JSON. A billing rename changes `mh_menu.name` not `id`, so an
  id-keyed mapping keeps deducting with no "change name" step.
- Removed the hardcoded `mh_stock_categories` seed. Arming list now dynamic:
  `mh_menu.cat` (distinct) ∪ `mh_categories` ∪ armed-orphans.
- Client (`StockSyncSheet`): picker fetches `mh_menu` live (grouped by cat,
  value = id), stores `menu_item_id` + current name snapshot; existing mappings
  show the LIVE name via id and a "Link to menu / Re-point" action; menu names
  no longer derived from settled bills (bills read only for pending split).
Legacy name-only maps (e.g. omlet) keep working via the name fallback and can
be linked to the menu from the UI. Same PR #20.

### 2026-11-25 (later 2) — Bill line category key is `cat`, not `category`
Real blocker behind omlet never deducting. Billing app writes each
`mh_customers.items` line as `{"id","cat","qty","name","price","times"[]}` —
category under **`cat`**. Both `mh_preview_bill_stock` (read `li->>'category'`)
and the web client's bill-line parse (`li.category`) read null, so every line
was dropped by the armed-category join / grouped as uncategorised, and nothing
deducted even when mapped + category armed. Fixed both to
`coalesce(cat, category)`. Confirmed live: after the fix the backfill returned
`applied=2` on bill 7fa81653… (omlet 8 + omlet double 4 deducted). Also note:
these bills are Devanagari (ऑमलेट / ऑमलेट डबल), `cat:"Egg"`, armed as `egg`.
Bill ids are TEXT (uuid-shaped here but the column is text). Same PR #20.

### 2026-11-25 (later) — Mapped item still shows unmapped (omlet) — DB fix
User mapped "omlet"/"omlet double" but Stock sync still listed them unmapped
(8 + 4 "sold untracked"). **Root cause is DB-side**, pre-existing in
`supabase-stock-sync.sql`, not the client:
- `mh_preview_bill_stock` computed `already_applied = (sl.id is not null)` —
  i.e. ANY `mh_stock_sync_log` row, **including a `status='unmapped'` row**. So
  once a line logged unmapped, `already_applied` stayed true forever;
  `mh_apply_bill_stock` then `continue`d past it on every replay, so mapping
  the item never deducted and the unmapped log row was never upgraded.
- A pure client fix is impossible: line 300 `revoke insert,update,delete on
  mh_stock_sync_log from authenticated` — only the SECURITY DEFINER RPC writes
  the log.
**Fix (needs the two functions re-run in Supabase — `create or replace`):**
1. `already_applied = (sl.id is not null and sl.status='applied')`.
2. apply RPC mapped-branch log insert: `on conflict … do update set status=
   'applied', … where mh_stock_sync_log.status <> 'applied'` — upgrades a stale
   unmapped row, guard keeps a real applied row untouched so no double-count.
Client: gap cards now detect an already-mapped name and show **"Apply now"**
(replay only, no re-pick) instead of "Map & apply"; toast tells the user to
run the SQL update if nothing applies. **ACTION FOR USER: run the updated
functions in `supabase-stock-sync.sql` against Supabase; until then the gaps
persist.** Same PR #20.

### 2026-11-25 — Stock-sync mapping: 3 fixes (web, mirrors Android)
Branch `claude/stock-sync-mapping-fix-98941d`. Client-side only, no DB
migration. All in `StockSyncSheet` (`index.html`).
1. **Duplicate-key crash fixed.** Mapping a name that was already mapped (or
   the same name in another casing) blind-INSERTed and hit
   `mh_item_map_name_uniq` (partial unique on `menu_name_norm where active`).
   New `upsertItemMap(name,itemId,ratio)`: look up the row by `menu_name_norm`
   (matches DB `mh_norm`), UPDATE it (set item, ratio, `active=true`) if found,
   else INSERT `active=true`. Both the queue "Map & apply" (`saveMapping`) and
   the proactive "Add mapping" (`saveManualMapping`) now upsert; dropped the
   old "already mapped" hard block so re-mapping overwrites the one row.
2. **Re-point on billing-app rename.** New `renameMapping(m,newName)` + a
   "Change name" button and inline grouped picker on each existing mapping.
   Drops any stale row under the target `menu_name_norm` first (so it never
   trips the uniq index), updates this row's `menu_name` (+`active=true`), then
   replays bills waiting under the new name.
3. **Category-grouped menu picker.** `groupMenuByCat()` builds `<optgroup>`s by
   the bill category each item sold under. Proactive add-mapping picker and the
   rename picker both use it (free-text input kept for not-yet-sold names).
Shared `replayWaiting(name)` helper replays logged-unmapped bills for a name.
Verified: `node --check` on the inline script passes; could not runtime-test
(sandbox blocks the React/htm CDN). PR opened, not merged.

### 2026-07-09 (later)
- **Stock-sync config made dynamic, not hardcoded.** Categories tab now reads
  `mh_categories` instead of the fixed `SYNC_CATS` array; Mapping tab gained a
  proactive "Add a mapping" form (menu name autocompleted from settled-bill
  items JSON, since no menu table exists); Stock moves gained an Export
  button (.xlsx, CSV fallback, mirrors the ledger export).
- **Bill #117 diagnosed and fixed.** `mh_stock_sync_pending` lists settled
  bills with no `mh_stock_sync_log` row — a bill whose lines are ALL in
  non-deducting categories never gets a log row, so it stayed "pending"
  forever with Apply doing nothing. Fixed client-side (splits pending into
  actionable/inert using bill lines already loaded, hides inert with a
  count) and in the view (added an EXISTS test requiring at least one
  deducting-category line). Client-side fix works without the migration.
- **`mh_categories` schema discovered — not row-per-category.** Real shape
  is `(id text, list jsonb)`: the billing app keeps its whole category list
  inside one JSON column. Two earlier guesses (a `name` column, then any
  text column) both failed against the real Postgres error
  (`42703: column cat.name does not exist`). Fixed:
  - Client flattens `list` (array-of-strings / array-of-objects /
    object-keyed-by-name / JSON-stored-as-text all handled) instead of
    reading columns.
  - SQL's `deducts_stock` boolean-on-`mh_categories` design was invalid
    (no per-category rows to flag). Replaced with `mh_stock_categories`
    keyed by normalized name — matching what the shipped admin screen
    (PR #16) already reads/writes. `supabase-stock-sync.sql` is runnable
    again with no placeholders.
  **Note for whoever applies the migration:** the file now does
  `CREATE TABLE IF NOT EXISTS mh_stock_categories` and seeds 4 names. If
  PR #16 already created that table with a different shape, reconcile
  before running.

### 2026-07-09
- **Flexible staff attribution.** Credit is no longer locked at import.
  `created_by` keeps the import-time attribution (now nullable — "leave
  unassigned" is an option in both bulk and one-by-one import), new
  `settled_by` records who actually collected the payment and is captured at
  settle time, and new `imported_by` always stamps whoever ran the import as
  pure audit metadata. Effective credit is `settled_by || created_by` via a
  `creditOf()` helper, used by the staff filter, row subtitles and export.
  Tapping "No" now opens a Payment-received sheet with a staff picker instead
  of silently toggling; admins can pick anyone, staff credit themselves;
  un-settling clears `settled_by`. Admins can also reassign from the entry
  detail sheet at any time. Staff filter gained an "Unassigned" option, and
  export now carries Credited to / Created by / Collected by / Imported by as
  separate columns.
  Verified: unassigned import writes `created_by:null` while still recording
  the importer; settling credits the collector; un-settling clears it; a bill
  imported to one staffer but collected by another files under the collector,
  not the importer.

### 2026-07-08
- **Stock moves paginated 10/page** with the ledger's exact pager (clickable
  numbers, 5-button window, safePage clamp). Card was a hard-coded
  `slice(0,6)`. Reaching the last page now auto-fetches the next 300 by
  growing the fetch limit — kept as a limit rather than appending, so a
  realtime refresh re-reads the same window instead of discarding the older
  pages the user paged into. Verified no fetch loop: settles once the server
  returns fewer rows than the limit.
- **Removed all `mh_parties` (supplier) dependencies from the web app** ahead
  of dropping the table: suppliers state + query, the supplier dropdown on
  ItemSheet, and the "also add to supplier's ledger" checkbox + ledger post on
  MoveSheet. Zero `mh_parties|supplier|party_id` matches left in `index.html`.
  **Feature loss:** nothing auto-posts a stock purchase into the cashbook
  anymore — purchases update stock only, the money side is manual. Can be
  re-added supplier-free if wanted.
  **Android side also done** — branch `claude/drop-mh-parties`,
  PR https://github.com/elearning-hue/inventory_android_app/pull/6 (8 files,
  not compiled — no Android SDK here, needs a build before merge).
  Full site list + drop SQL in `drop-mh-parties.md`. GitHub code-search API
  reports 0 hits on that private repo (not indexed) — clone and grep, don't
  trust the search API.
- **Ported two Android ledger changes** (source: android repo
  `inventory_android_app`, branch `claude/great-sanderson-23abf1`, file
  `web-changes-since-2.9.1.md`):
  1. **Reversal pairs excluded from totals.** New `countsEntry(e)` predicate
     (`!e.reversed && e.source!=="reversal"`) applied everywhere
     `isSettledEntry` already was — income, expense, pending sums,
     unsettledCount, chartBase. Fixes gross tiles: a reversed 1000 sale used
     to read as income 1000 + expense 1000; now neither side counts. Net was
     always right — the bug was the gross figures.
  2. **Partial settlement.** On a settled income entry, "Partial payment"
     records cash received and splits the shortfall into an unsettled income
     row (the receivable, excluded from totals so it shows as pending) plus a
     settled expense row of the same amount (keeps Dr/Cr balanced). Original
     untouched, flagged `partially_settled`. Both new rows carry the
     ORIGINAL entry's date, not today — else splitting an old bill scatters
     the pair into the current period and Dr/Cr looks unbalanced under a date
     filter. Balancing row's settle toggle is locked (generated, not entered)
     but NOT dimmed, since it still counts fully toward Expense.
     Known tradeoff carried over from Android: the balancing expense inflates
     the standalone Expense tile (it's contra-revenue, not a real cost). Net
     and Dr/Cr stay correct.
  Verified against the spec's test vectors: `income == 1250` (not 2250,
  proving reversal exclusion), partial 1000-bill/600-paid gives
  income 1000 / expense 400 / net 600 / pending 400, and after settling the
  rest income 1400 / net 1000.
- **`settle-flag-spec.md` written** — functional spec for the settled-only
  totals rule so the Android app can implement it identically. Includes the
  `settled != false` predicate rationale (null/legacy rows must keep
  counting), formulas, UI strings, what deliberately does NOT change, and a
  5-row test vector whose key assertion is `income == 1250`.
- **R1 schema + RPC drafted** in `supabase-stock-sync.sql` after user resolved
  all four blockers (menu names only, no duplicate lines, billing app doesn't
  touch stock, categories come from `mh_categories`). Not applied yet.
- **R1 architecture decided:** billing app initiates on settle (resolves
  mappings, prompts on unmapped items), then calls one atomic Postgres RPC
  that inserts the stock moves, decrements qty, and writes a deduction audit
  row. Rejected pure DB trigger (cannot prompt a human; would either drift
  silently or block settlement) and rejected raw client-side table writes
  (repeats the A-P0-2 lost-update race). See R1 above.
- Created this `memory.md`. Logged R1 cross-app inventory sync request.
- **Unsettled entries excluded from totals.** `settled === false` no longer
  counts toward Income/Expense/Net or the cashflow chart; pending amounts
  shown separately. Predicate `settled !== false` so legacy/null rows still
  count. (`c7ca553`)
- **Ledger Reversal Entry.** No delete; tapping a row opens a detail sheet
  with "Reversal entry" which posts an equal opposing entry
  (`source:"reversal"`, `ref:<original id>`) and flags the original
  `reversed:true`. Reversals and already-reversed rows can't be re-reversed.
  Needs the `reversed` column. (`f0302ad`)
- `android-sync.md` created — tracks which web changes need porting to the
  Capacitor Android app. (`a64bf70`)
- Google Translate top banner killed (modern GT injects a bare
  `iframe.skiptranslate` under body). (`2c666a9`, `f692f19`)
- Header "Gavthan Manager" -> "Gavthan"; language dropdown replaced by a
  single EN/Marathi toggle button driven by the `googtrans` cookie.
  (`3e497e8`)

### 2026-07-07 and earlier
- **Top-3 audit P0 fixes** (`3fdce64`): realtime refresh no longer unmounts
  open sheets and wipes typed input; supplier purchase posts as `expense`
  not `credit` (was counted as income); dates use local calendar via
  `localISO()` not UTC (late-night IST entries were filing to the previous
  day/month). Also added `supabase-rls.sql`.
- Fixed blank page when using filters with Google Translate active
  (patched `Node.removeChild`/`insertBefore`). (`d12511e`)
- Favicon/crest branding, Marathi widget, Dr/Cr columns widened to 76px for
  6-digit figures, rupee symbol removed from table cells only. (`96a8ddf`)
- Modern minimal UI refresh, settle-status filter, login cleanup.
  (`8f1aac4`)
- Accessibility pass: keyboard nav, focus rings, SVG icons replacing emoji,
  tabular figures, 44px touch targets. (`68acbb0`)

---

## OPEN QUESTIONS FOR USER
1. R1 blockers 1–4 above — especially: do bill line items have a stable menu
   item id, and does the billing app already touch stock today?
2. Has the `reversed` column been added to `mh_ledger` yet?
3. Has `supabase-rls.sql` been reviewed/applied? Still the top launch
   blocker.

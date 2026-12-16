# Digimon Card Game EV Calculator

Live booster box expected value calculator + price spike scanner for the **Digimon Card Game** (English). Streams real-time analysis from TCGPlayer prices via [TCGCSV](https://tcgcsv.com).

Supports **14 sets**: BT-22 through BT-27, RB-01, RSB-2.0, EX-09 through EX-13, and AD-01 (Digimon Generation).

## Running locally

```bash
npm install
npm run dev          # ts-node — http://localhost:3007
npm run build        # compile to dist/
npm start            # run compiled build
```

Requires Node.js ≥ 22.

## How EV is calculated

### Pack structure

**Standard booster boxes** (BT-XX main sets) — 24 packs/box, 4 slots per pack:

| Slot | Count | Pool |
|------|:-----:|------|
| Common | 6 | Common (Normal) |
| Uncommon | 3 | Uncommon (Normal) |
| Rare | 2 | Rare (Foil, guaranteed) |
| Hit | varies | Super Rare, Secret Rare, Alt Art, SP, and variant buckets |

Non-standard boxes (EX series, RB-01 12-pack, BT-25 premium, AD-01 mega-reprint) are fully self-contained — they supply their own `packsPerBox` in the per-set config and do not inherit Standard defaults. Note the EX series is **24 packs/box**, same as Standard BT; only RB-01 is genuinely 12. EX boxes differ from Standard in pack composition (3C+2U+1R filler) and in hit-slot count — EX-12 and EX-13 have 3 hit slots where EX-09/10/11 have 2, which the config expresses as a doubled Limited Foil rate.

### Rarity buckets (19 total)

**Base rarities (9):** `Common` `Uncommon` `Rare` `Super Rare` `Secret Rare` `Special Rare` `Ultimate Rare` `Ultra Rare` `Promo`

**Variant buckets (10):** `Alt Art` `SP` `Textured` `Textured Alt Art` `Signed` `Full Art` `Extended Art` `Limited Foil` `Gold Border` `Rare Pull`

Variant detection rules (applied to the product name suffix, first match wins):
- `(Textured Alternate Art)` → `Textured Alt Art`
- `(Textured)` → `Textured`
- `(Signed)` → `Signed`
- `(Full Art)` → `Full Art`
- `(Extended Art)` → `Extended Art` — first seen in EX-13; 6 Rare-base cards at ~2.5x a plain Rare. Bucketed separately so it cannot inflate the guaranteed Rare filler slot
- `(Limited Foil)` → `Limited Foil`
- `(Gold Border)` → `Gold Border`
- `(Rare Pull)` → `Rare Pull`
- `<CardName> - <SETCODE-NUM> (Alternate Art)` (e.g. `BT2-047`, `EX1-068`) → `Gold Border` — BT-25 reprints that reuse the "(Alternate Art)" suffix but reference an older set's card number; checked before the general Alt Art rule below
- `(Alternate Art)` → `Alt Art` (unified — all base rarities; also matches the TCGCSV typo `(Altermate Art)` seen on one EX-12 card)
- `(SP)` → `SP` (unified — all base rarities)

Non-booster products return `null` from `resolveRarity()` and are excluded entirely from EV math and the spike scanner. This covers Box Toppers, Box Promotion Packs, Pre-Release cards, Judge/Event Packs, tournament promos (Evolution Cup, Regionals, Championship Tamers Pack, Ultimate Cup, Regulation Battle, any "<Set> Release Event" promo, World Championship), special sets (Premium Heroines, Digimon Animation Series, Liberator Debuggers Set, Tamer's Evolution/Selection Box, Resurgence Booster Reprint, Digimon Adventure Box), and Token cards — see `NON_BOOSTER_RE` in `src/tcgcsv.ts` for the exact pattern list.

Suffixes that are part of the card *name* rather than a rarity marker — `X Antibody`, `Human Form`, `Species Form`, `Reprint`, `Awakened`, and bare set-code references like `BT24-003` — deliberately fall through to the base rarity. `(Awakened)` cards price in line with their plain counterparts (an Uncommon Awakened is $0.30 against $0.29), which is the check that confirms they are not a variant tier.

A variant bucket with priced cards but **no configured pull rate** contributes $0 to EV. That is easy to miss, so the hit-slot table renders such buckets as a greyed row below the total, marked "no pull rate configured" — `Extended Art` in EX-13 is the current example. Give the bucket a rate in its per-set config to fold it into the EV.

### Price aggregation

EV calculation groups cards by **rarity only** (not subType). After non-booster filtering, rarity buckets are naturally homogeneous in subType: Common/Uncommon have Normal prices, Rare/SR/SEC/variants have Foil prices. No explicit subType filter is needed.

### Pull rate config

Rates live in three layers that deep-merge at runtime:

| File | Purpose |
|------|---------|
| `config/pull-rates.global.json` | Empty — no truly global rates for Digimon |
| `config/pull-rates.default.json` | Standard BT baseline (24 packs, 6C+3UC+2R/pack) |
| `config/pull-rates-{set-id}.json` | Per-set overrides; non-Standard sets are fully self-contained |

Rates are stored as `{ "oneInXPacks": N }` integers (human-readable inverse probability). The loader converts to per-pack decimals at runtime.

Sets with `"_placeholder": true` in their config show a yellow caveat banner in the UI — rates are community estimates and may not reflect actual pull odds.

## Price spike scanner

After each EV analysis, a background scan streams through all booster-pullable cards in the set priced ≥ $1 and checks for:

- **Daily spike** — recent NM sales average ≥ 25% above TCGPlayer market price AND ≥ $1 higher
- **Weekly spike** — same threshold compared to 7-day-ago price from the SQLite price history

Price history is maintained by a daily 7z archive ingest from TCGCSV (runs at 21:00 UTC via cron), with a 10-day backfill on first boot. History is pruned to 30 days.

## Deployment (Railway)

```toml
# railway.toml — volume mounted at /data, DB_PATH=/data/price-history.db
```

```
# Procfile
web: node dist/server.js
```

Set environment variable `DB_PATH=/data/price-history.db` on the Railway service. `PORT` is injected automatically.

## Architecture

```
src/
  server.ts             Express — SSE endpoints /api/analyze, /api/scan-set, /api/sets (serves defaultSetId), /api/pull-rates
  sets.ts               Set registry (14 sets, groupIds, default set BT-27)
  types.ts              Rarity union (18 buckets), SubType, SlotBreakdown, EvResult
  tcgcsv.ts             TCGCSV API client — fetchProducts, fetchPrices, resolveRarity (nullable), matchPrices
  calculator.ts         EV calculation — Standard/non-Standard branching, 4-slot model, hitBreakdown
  pull-rates-loader.ts  Three-layer config merge, oneInXPacks → decimal, isPlaceholder flag
  spike-check.ts        TCGPlayer latestsales API — daily/weekly spike detection
  latestsales.ts        TCGPlayer mpapi POST client (browser UA spoofing)
  archive-ingest.ts     TCGCSV 7z archive download + SQLite ingest (category 63)
  price-history-db.ts   SQLite WAL — upsertPrices, queryHistory, pruneOldRows
config/
  pull-rates.global.json
  pull-rates.default.json
  pull-rates-{set-id}.json  (one per set)
public/
  index.html            Self-contained webapp (vanilla HTML/CSS/JS, no build step)
```

## Data sources

- **[TCGCSV](https://tcgcsv.com)** — card names, rarities, and live prices (~24hr TCGPlayer cache). Category ID **63** (Digimon Card Game English).
- **TCGPlayer latest-sales API** — NM sales data for spike detection. No API key required (uses browser UA spoofing).

Pull rates are community estimates — Bandai does not publish official pack odds.

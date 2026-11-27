# OddsJam & OpticOdds — Technical Reverse-Engineering Study (via REA)

Static and semantic reverse-engineering analysis of **OddsJam** (`https://oddsjam.com`, Next.js Turbopack production build `gIuDMJ9cv7RPNnnzn4hWU`) and its underlying **OpticOdds** data & push infrastructure (`https://app.opticodds.com` / `https://api.opticodds.com`), executed with **[REA (`morluto/rea` v6.10.1)](https://github.com/morluto/rea.git)** (`analyze-javascript-application`).

---

## Repository Contents

### Primary Technical Report
- **[`ODDSJAM_REVERSE_ENGINEERING_REPORT.md`](./ODDSJAM_REVERSE_ENGINEERING_REPORT.md)** — Complete 10-section technical architecture report covering:
  1. **Network Architecture & Transport** (REST polling intervals, SSE `EventSource` streams, custom EV WebSocket handshake & frames, 100ms UI micro-batching, Pre-Match vs Live isolation, and HMAC-SHA256 request signing).
  2. **Canonical Market Taxonomy & Full Market Vocabulary** (`1,223` canonical markets across `13` Main, `387` Player Props, and `823` Alternate/Period/Team/Stat/Combo markets; `displayType` 1-way vs 2-way `Yes`/`No` rules; `player_id` entity joining).
  3. **Cross-Market / Synthetic Equivalence Rules** (`11` canonical equivalence pairs including `1X2 <-> Double Chance`, `DNB <-> Asian Handicap 0.0`, `3-Way Handicap <-> 2-Way Spread ±0.5`, `Clean Sheet <-> Opponent Team Total 0.5`, `YRFI/NRFI <-> 1st Inning Total 0.5`, Prediction Markets `Yes/No <-> ML`, plus all `7` `dangerous_text` house-rule warning enums).
  4. **Granularity, Deduplication, `"My Books"` Filtering & Clone Sportsbooks** (per-market/line best-pair grouping vs `is_expanded` alternate surfacing, server-side `sportsbook[]` intersection, and Kambi / Entain-BetMGM / Bovada-Bodog / BetOnline-LowVig / 1xBet-22Bet-Melbet clone behavior).
  5. **Middles Engine Logic** (eligible 2-way continuous-line markets, exact `percentage` & `distance` math, sort orders, and exact `distance === 0.5` push-middle handling).
  6. **Positive EV (+EV) & No-Vig Fair Odds Engine** (`Pinnacle` / `Circa` / `OddsJam` / custom `ev_formula.book_weights`, 100-iteration bisection Power devig, Multiplicative, Additive, Shin, Worst-Case, `max_market_width = 50` cents, Quarter-Kelly sizing, `[null, 10, 5, 1]` stake rounding ladder, and 50-step bisection order-book VWAP liquidity blending).
  7. **Entity Resolution** (`fixture_id`, `game_id`, `team_id`, `player_id`, `source_ids`, `rescheduled_from`/`rescheduled_to` drift guards, and Youth/Reserve/Women/SRL/Esports league-slug isolation).
  8. **Staleness, Suspension, Locked Odds & Outlier Filtering** (`locked-odds` SSE frames, 3s pinned-row line-shop verification, `POST /api/backend/v2/betting-tools/expire` feedback loop, and `ODDS_ERROR` palpable-error rejection).
  9. **Scaling to 200+ Sportsbooks ($O(B)$ Canonical Price Matrix) & 3-Tier Deep-Linking** (avoiding $O(B^2)$ pairwise explosion via canonical outcome slots + monotonic line envelopes; `desktop` URL vs `state_links` geo-templated schemes vs Direct-Bet order gateways for `Kalshi`, `Prophet X`, and `Polymarket`).
  10. **Summary Reference & Deliverable Index**.

---

### Structured Machine-Readable Deliverables (`results/`)
| File | Description |
| :--- | :--- |
| [`results/01_endpoint_and_stream_inventory.json`](./results/01_endpoint_and_stream_inventory.json) | **Deliverable 1** — Complete inventory of 15 REST, SSE, and WebSocket endpoint groups, HMAC signing headers, and exact query/body parameters. |
| [`results/02_verbatim_and_schema_verified_payloads.json`](./results/02_verbatim_and_schema_verified_payloads.json) | **Deliverable 2** — Verbatim & Zod-verified sample JSON payloads (`v2/arbitrage`, `v2/middle` full & push, `v2/hold`, `v2/edge`, `wss` `ev_hit`, `/game-odds`, OpticOdds v3 SSE `odds`, and Pro Screen `update_index`). |
| [`results/03_canonical_markets_catalog.json`](./results/03_canonical_markets_catalog.json) | **Deliverable 3** — Complete `1,223`-entry canonical market catalog extracted from the production bundle (`13` Main, `387` Player Props, `823` Alternate/Period/Stat markets + OpticOdds numerical market IDs & `13` `displayType` configs). |
| [`results/04_cross_market_equivalence_rules.json`](./results/04_cross_market_equivalence_rules.json) | **Deliverable 4** — `11` canonical cross-market equivalence rules, `added_bet_names` / `cross_line_comparison` schemas, and all `7` `dangerous_text` settlement-mismatch enums. |
| [`results/05_formulas_and_scalable_engine_design.json`](./results/05_formulas_and_scalable_engine_design.json) | **Deliverable 5** — Exact mathematical formulas extracted from module `837978` (`227s3ofnba0l1.js`) and scalable $O(N_{\text{books}})$ Canonical Price Matrix blueprint. |
| [`results/sportsbooks_and_leagues_catalog.json`](./results/sportsbooks_and_leagues_catalog.json) | Complete catalog of `195` canonical sportsbooks/exchanges/DFS/prediction markets and `321` canonical leagues extracted from the production bundle. |

---

### REA Evidence Summaries (`rea-evidence/`)
- [`rea-evidence/oddsjam-next-summary.json`](./rea-evidence/oddsjam-next-summary.json) & [`rea-evidence/oddsjam-next-routes.json`](./rea-evidence/oddsjam-next-routes.json) — REA SHA-256-sealed evidence summary (`ev_e0789bc072f3c87ffb09364d3e4801d79456f2d57f914cdb3e70ac42c14e2f68`) for OddsJam's Next.js Turbopack production bundle.
- [`rea-evidence/opticodds-core-summary.json`](./rea-evidence/opticodds-core-summary.json) & [`rea-evidence/opticodds-routes.json`](./rea-evidence/opticodds-routes.json) — REA SHA-256-sealed evidence summary (`ev_130ab7ced069ee1979ca97ec3b350fb2d61825f4d9bbcac3c7f1a7b8d3652899`) and extracted API route table for OpticOdds' SPA bundle.
- Additional ecosystem SDK evidence summaries: `oddsjam-api-whl-evidence.json`, `opticodds-mcp-summary.json`, `sports-sdk-optic-odds-summary.json`, and `winible-oddsjam-summary.json`.

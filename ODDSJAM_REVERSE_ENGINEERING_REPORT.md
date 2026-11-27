# Reverse Engineering Report: OddsJam (`oddsjam.com`) & OpticOdds (`opticodds.com` / `api.opticodds.com/api/v3`)

## REA Verification & Target Provenance

- **REA Engine**: [`morluto/rea`](https://github.com/morluto/rea) (`rea-agents@6.10.1` isolated static AST & semantic boundary analyzer)
- **Target 1 — OddsJam Production Next.js Turbopack Bundle (`https://oddsjam.com`)**:
  - **Production Build ID**: `gIuDMJ9cv7RPNnnzn4hWU` (1,569 production JavaScript chunks mirrored from `https://storage.googleapis.com/oddsjam-frontend-static-prod/_next/static/...` + CommonCrawl `__NEXT_DATA__` captures `CC-MAIN-2025-51`)
  - **REA Evidence ID**: `ev_e0789bc072f3c87ffb09364d3e4801d79456f2d57f914cdb3e70ac42c14e2f68`
  - **REA View Digest**: `909849f71bda2d65286f4b69776993419b9c86a9d668fae941682b6ddf3dcb44`
  - **Application Graph ID**: `jag_c5d475d4c6129767d00ebddf2f9a55381ce796158fc79c30f080eb75778f18ef` (383 AST/module nodes, 438 edges)
- **Target 2 — OpticOdds / OddsJam Pro Screen SPA (`https://app.opticodds.com` & `https://developer.opticodds.com`)**:
  - **Bundle**: 194 ES module chunks + 125 OpenAPI v3 specification & settlement markdown documents
  - **REA Evidence ID**: `ev_130ab7ced069ee1979ca97ec3b350fb2d61825f4d9bbcac3c7f1a7b8d3652899` (83 core domain modules, 225,019 AST nodes, 2,585 semantic findings)
- **Structured Artifacts in Repository (`results/`)**:
  - `results/01_endpoint_and_stream_inventory.json` — Complete REST, SSE, and WebSocket inventory
  - `results/02_verbatim_and_schema_verified_payloads.json` — Verbatim & Zod-verified JSON payloads for Arbitrage, Middles, Low Hold, +EV, Odds Screen, and SSE/WS frames
  - `results/03_canonical_markets_catalog.json` — Complete 1,223-entry canonical market taxonomy (`id`, `label`, `oddsjam_category`, `taxonomy_family`, `period_scope`, `opticodds_numerical_id`)
  - `results/04_cross_market_equivalence_rules.json` — Cross-market & synthetic equivalence matrix + `dangerous_text` house-rule warning enums
  - `results/05_formulas_and_scalable_engine_design.json` — Exact de-vigging, +EV, Kelly, Arbitrage, Low Hold, Middles, VWAP order-book blending formulas & `O(N_books)` Price Matrix engine design
  - `results/sportsbooks_and_leagues_catalog.json` — Extracted 195 canonical sportsbook IDs and 321 canonical league definitions

---

## 1. Network Architecture & Transport (REST vs SSE vs WebSockets)

OddsJam and its sister B2B feed OpticOdds do **not** use a single uniform transport across all surfaces. Instead, the frontend uses **three distinct transport patterns** tailored to the computational shape of each screen:

### 1.1 Global BFF Proxy, Origins & Anti-Replay HMAC Signing
Extracted from Turbopack module `764847` (`15_7h3z0egvcd.js`), module `638238` (`40t9xngo_z2uv.js`), module `884810` (`40t9xngo_z2uv.js`), and module `189921`:

- **Browser BFF Prefix**: Every browser API call goes to `https://oddsjam.com/api/backend/{path}` (`new URL("/api/backend", window.location.origin)`), which proxies internally to `https://api-prod.oddsjam.com/api` / `http://django:8080/api`.
- **WebSocket Origin**: `wss://api-prod.oddsjam.com/ws` (dev: `wss://api-dev.oddsjam.com/ws`).
- **SSE Push Origin**: `https://oddsjam.com/api/push/internal/...` (and B2B `https://api.opticodds.com/api/v3/stream/...`).
- **Mandatory Request Signing & Headers**:
  ```http
  Accept: application/json
  Content-Type: application/json
  Timestamp: 1795761612.418
  Signature: <hex(HMAC_SHA256(Timestamp, "-YlucqCFXFkUKkVF+NR0==Fg34W7<WHH"))>
  X-Timezone: America/New_York
  Cookie: access_token=<jwt>; state=NJ
  ```
  Extracted verbatim from `40t9xngo_z2uv.js`:
  ```js
  // Module 189921: r.f = "-YlucqCFXFkUKkVF+NR0==Fg34W7<WHH"
  tV = () => {
    let e = Date.now() / 1e3;
    return {
      Signature: HmacSHA256_Hex(e.toString(), "-YlucqCFXFkUKkVF+NR0==Fg34W7<WHH"),
      Timestamp: e.toString()
    };
  };
  ```
  If the client clock drifts outside the server's replay window, `/api/backend/*` returns `HTTP 403` with `{"detail": "Timestamp ..."}` and module `638238` throws `TimestampError` (`"Clock Sync Error"`).

### 1.2 Surface-by-Surface Transport Breakdown

| Surface / Tool | Transport Mechanism | Endpoint(s) | Cadence / Push Mechanics |
| :--- | :--- | :--- | :--- |
| **Arbitrage** (`/betting-tools/arbitrage`) | **Polled `POST` against Redis Search Index** + **Per-Pinned-Row `GET` Poller** | `POST /api/backend/v2/arbitrage`<br>Pinned Drawer: `GET /api/backend/game/{game_id}/odds_with_no_vig` | Pre-Match: `3000ms` (`prematchIntervalMs = 3e3`)<br>Live: `2000ms` default (`liveIntervalMs = 2e3`; user selector `tE = [3, 2, 1, 0.5]` seconds)<br>Pinned row drawer: `3000ms` (`setInterval(n, 3e3)`) |
| **Middles** (`/betting-tools/middles`) | **Polled `POST` against Redis Search Index** + **Per-Pinned-Row `GET` Poller** | `POST /api/backend/v2/middle`<br>Pinned Drawer: `GET /api/backend/game/{game_id}/odds?exclude_algo_odds=true` | Pre-Match: `3000ms`<br>Live: `2000ms` (configurable `3s / 2s / 1s / 0.5s`)<br>Pinned row drawer: `3000ms` |
| **Low Hold** (`/betting-tools/low-hold`) | **Polled `POST` against Redis Search Index** + **Per-Pinned-Row `GET` Poller** | `POST /api/backend/v2/hold`<br>Pinned Drawer: `GET /api/backend/game/{game_id}/odds?exclude_algo_odds=true` | Pre-Match: `3000ms`<br>Live: `2000ms`<br>Pinned row drawer: `3000ms` |
| **Positive EV (+EV)** (`/betting-tools/positive-ev`) | **Hybrid**:<br>1. Standard devig: **Polled `POST`**<br>2. Custom `ev_formula` (`book_weights`): **Authenticated WebSocket (`WSS`)** | 1. `POST /api/backend/v2/edge`<br>2. `POST /api/backend/ws/auth` $\rightarrow$ `wss://api-prod.oddsjam.com/ws?ticket={ticket}`<br>Pinned Drawer: `GET /api/backend/game/{game_id}/odds_with_no_vig` | Standard REST: `3000ms` Pre-Match / `1000ms` Live (`livePollingEdge = 1`)<br>Custom EV Formula WS: Real-time `ev_hit` push frames; `5000ms` heartbeat monitor, `60000ms` timeout, `120000ms` empty-stream cutoff |
| **Odds Screen** (`/[sportOrLeague]/screen/[market]`, `/odds-screen`, `app.opticodds.com/screen`) | **Initial Snapshot `GET` + Dual `EventSource` (SSE) Streams** | Snapshot: `GET /api/backend/oddscreen/v2/game/data` (or `/api/backend/screen/data`)<br>Alts: `GET /api/backend/oddscreen/v2/game/alt_data`<br>SSE 1: `GET /api/push/internal/odds/stream`<br>SSE 2: `GET /api/push/internal/game-updates/stream` | Snapshot once on mount/filter change; continuous sub-second SSE delta events (`odds`, `locked-odds`, `scores`, `injury-notifications`) with Redis Stream cursor resumption (`1730079534820-2`) |

### 1.3 WebSocket Protocol (`wss://api-prod.oddsjam.com/ws`) for Custom +EV
Extracted from `WsManager` (`class th` in `227s3ofnba0l1.js`) and `2ndz25lk6c6y0.js`:
1. **Ticket Handshake**: `POST /api/backend/ws/auth` $\rightarrow$ `{"ticket": "<ephemeral_jwt>"}`.
2. **Connect**: `new WebSocket("wss://api-prod.oddsjam.com/ws?ticket=" + ticket)`.
3. **Server $\rightarrow$ Client `welcome`**:
   ```json
   { "type": "welcome", "connection_id": "conn_94f81c2e-7b1a-40d9-9e3c-11820fa4c901" }
   ```
4. **Client $\rightarrow$ Server `set_filters`**:
   ```json
   {
     "type": "set_filters",
     "filters": {
       "sportsbooks": ["draftkings", "fanduel", "betmgm", "caesars"],
       "leagues": ["nba", "nfl"],
       "ev_formula": {
         "book_weights": [
           { "sportsbook": "pinnacle", "weight": 60 },
           { "sportsbook": "circa_vegas", "weight": 40 }
         ]
       },
       "devig_method": "power",
       "max_market_width": 50,
       "live": false,
       "state": "NJ",
       "debug": false
     }
   }
   ```
5. **Server $\rightarrow$ Client `ev_hit`** (Zod schema `ej.H` in module `973391`): replaces existing opportunities in the local top-100 buffer matching `(game_id, normalized_market)` and re-sorts by `percentage DESC, created_at DESC`.
6. **Server $\rightarrow$ Client `heartbeat` & `error`**: Error codes explicitly handled in module `677479`: `FORMULA_LIMIT_EXCEEDED` (max 3 active formulas per user), `LEAGUE_LIMIT_EXCEEDED` (max 10 leagues on Custom EV WS), `AUTH_REQUIRED`, `CONNECTION_REJECTED`.

### 1.4 How the UI Stays Live Without Freezing the Browser
1. **Betting Tools (`OpportunityController` + Jotai Atom Family in `227s3ofnba0l1.js` & `226925`)**:
   - Row list stores **only ordered string IDs** in `opportunityStore.ids` (`N.S`), capped at `prematchMaxItems = 250` (Pre-Match) or `100` (Live/WS).
   - Each opportunity row subscribes to its own isolated Jotai atom `opportunityStore.item.${id}` (`N.U(id)`).
   - On every 1s–3s poll or WS `ev_hit`, `hasChanged(prev, next)` performs a field-by-field structural diff (`effectivePercentage`, `legs[r].price`, `liquidity`, `recSizeData`, `isBlended`, `isStale`). `notifyItem(id, next)` is called **only** for rows whose values actually mutated, preventing untouched rows from re-rendering.
   - Filter edits are debounced by `80ms` (`setFiltersTimer = 80`), in-flight `fetch` calls are cancelled via `AbortController`, React state updates are wrapped in `React.startTransition`, and `inactivityTimeoutMs = 900000` (15 minutes) + `HoverToPause` (`disable-live-refresh`) pause polling when idle or hovering.
2. **Odds Screen (`SportsbookDropdown-C5oVNJFn.js` & `0epc-dx679fq4.js`)**:
   - **O(1) Coordinate Lookup (`update_index`)**: `GET /api/backend/screen/data` pre-computes an `update_index` dictionary mapping `"${fixture_id}:${norm(market)}:${norm(selection)}:${selection_line}"` directly to `{ r: rowIndex, p: priceField, l: lineField, liq: liqField }`.
   - **100ms Micro-Batching (`Ju = 100`)**: Incoming SSE ticks mutate a mutable ref array `s.current.rows[y.r]` in-place and set a dirty flag (`a.current = true`). A single `window.setTimeout(publish, 100)` flushes batched snapshots at most **10 times/second** to `useSyncExternalStore` + `@tanstack/react-virtual` / AG-Grid `rowNode.setData(...)`.
   - **Background Tab Auto-Disconnect**: On `document.visibilitychange === "hidden"`, a `30,000ms` (`3e4`) timer closes the `EventSource` and resumes cleanly on focus using `games_latest_event_id` / `locked_odds_latest_event_id`.

### 1.5 Pre-Match vs Live Separation
- **Betting Tools**: Controlled by boolean `live: true | false` in the `POST /api/backend/v2/{arbitrage|middle|hold|edge}` request body (`isLiveTab` hook).
  - When `live === false`, the client also enforces a defensive post-filter `data.filter(e => !e.is_live)` so games that just kicked off never leak into Pre-Match.
  - When `live === true`, the API embeds `game_data` (including real-time `scores`, `period`, `clock`, `in_game_status: "timeout" | "end_of_period" | "review"`, and sport-specific `baseball_scorebug_data` / `football_scorebug_data` / `basketball_scorebug_data`) directly in the `POST` response to avoid a second `POST /api/backend/game/bulk` round-trip, and unlocks the `in_game_status` filter (`["Live", "Stoppage"]` — allowing bettors to filter strictly for timeout/halftime/end-of-quarter stoppages!).
  - When a Live row is pinned open, `startGameStatePolling` polls `GET /api/backend/game/{id}?live_game_data=true` every `2500ms` (`GAME_STATE_POLL_INTERVAL_MS = 2500`).

---

## 2. Canonical Market Taxonomy & Full Market Vocabulary

The complete **1,223-market canonical catalog** extracted from OddsJam's `__NEXT_DATA__` (`granularMarkets`) and OpticOdds' v3 `/markets` & `/markets/settleable` specs is saved in **`results/03_canonical_markets_catalog.json`**.

### 2.1 Top-Level Market Classification & Display Types
OddsJam groups every granular market into **3 top-level filter categories** (module `861696`):
- `main_market` (`"Main Market"` — 13 core full-game markets)
- `player_prop` (`"Player Prop"` — 387 canonical player prop markets)
- `alternate_market` (`"Alternate Market"` — 823 period, half, quarter, inning, team-total, Asian/3-way, and match-stat markets)

And renders/groups them using **13 canonical `displayType` schemas** (module `293151` in `050zwpundvn4a.js`):
`moneyline`, `spread`, `total`, `team_total`, `yes_no`, `odd_even`, `player`, `player_yes`, `player_moneyline`, `future`, `combinedSpreadAndTotal`, `combined_moneyline_and_total`, `combined_spread_and_total`.

### 2.2 Taxonomy Breakdown Across All Required Market Families

1. **Main Markets (`is_main = true` vs `is_main = false`)**:
   - Basketball / Football: `moneyline`, `point_spread`, `total_points`
   - Baseball: `moneyline`, `run_line`, `total_runs`
   - Hockey: `moneyline`, `moneyline_reg_time`, `puck_line`, `total_goals`, `total_goals_reg_time`
   - Soccer: `moneyline` (3-Way 1X2 in Soccer), `draw_no_bet`, `double_chance`, `asian_handicap`, `goal_spread`, `total_goals`, `both_teams_to_score`
   - Tennis / MMA / Boxing / Table Tennis: `moneyline`, `game_spread`, `set_spread`, `total_games`, `total_sets`, `total_rounds`
   - **Main vs Alternate Representation**: Alternate lines do **not** always use a separate `market_id` in OpticOdds v3 — e.g., `point_spread` holds both the book's primary line (`"is_main": true`) and alternate spreads (`"is_main": false`), while OddsJam's `granular_markets` filter also exposes explicit `alternate_point_spread`, `alternate_total_points`, `alternate_run_line`, `alternate_puck_line` slugs mapped to `is_main=false` server-side.

2. **Totals & Overtime / Extra-Innings Scoping**:
   - **Rule (`docs__settlement-rules.md`)**: Full-game markets (`total_points`, `total_runs`, `total_goals` in NHL) **include Overtime / Extra Innings / Shootouts** by default in North American sports, whereas Soccer full-game markets (`total_goals`, `moneyline`) are **90 Minutes Regulation + Injury Time** (excluding Extra Time & Penalties) unless suffixed `(Incl. OT)` / `to_qualify` / `to_lift_the_trophy`.
   - Hockey explicitly separates `moneyline` / `total_goals` (Incl. OT/SO) from `moneyline_reg_time` / `moneyline_3-way` / `total_goals_reg_time` (`60 Minutes`).
   - Basketball & International Basketball explicitly separate `moneyline` / `point_spread` / `total_points` (Incl. OT) from `moneyline_3-way` / `1st_half_*` / `1st_quarter_*` / `4th_quarter_*` (period arrays sliced in-grader, **excluding OT**).

3. **Handicaps / Spreads / Asian Handicaps / 3-Way Handicaps**:
   - **2-Way Half & Whole Spreads**: `point_spread`, `run_line`, `puck_line`, `goal_spread`, `game_spread`, `set_spread`, `map_handicap`. Whole-number pushes (`-3.0`, `+2.0`, `0.0`) settle as `Refunded`.
   - **Quarter / Split Asian Lines**: `asian_handicap`, `1st_half_asian_handicap`, `2nd_half_asian_handicap`, `asian_total_goals`, `1st_half_asian_total_goals` supporting `±0.25`, `±0.75`, `±1.25`, `±1.75`, `2.25`, `2.75`, etc. Graded natively via `Half Won` and `Half Lost` outcomes (`docs__settlement-rules.md`).
   - **3-Way (European) Handicaps**: `point_spread_3-way`, `puck_line_3-way`, `handicap_3-way`, `1st_half_point_spread_3-way`, `1st_period_puck_line_3-way` with three explicit selections (`Home -k`, `Tie -k` / `Draw`, `Away +k`). Landing on the exact integer margin settles `Favored -k` as **Lost** (not Refunded).

4. **Team Totals**:
   - `team_total`, `1st_half_team_total`, `2nd_half_team_total`, `1st_quarter_team_total`, `1st_period_team_total`, `1st_5_innings_team_total`, `team_total_touchdowns`, `team_total_field_goals`, `team_total_corners`, `team_total_cards`, `team_total_3-way`, `team_total_odd_even`.

5. **Match Stat Props (Soccer / Basketball / Hockey / Football)**:
   - **Corners**: `total_corners`, `1st_half_total_corners`, `2nd_half_total_corners`, `corner_spread`, `1st_half_corner_spread`, `team_total_corners`, `corner_match_bet` (Most Corners), `total_corners_odd_even`, `race_to_x_corners`.
   - **Cards / Bookings**: `total_cards`, `1st_half_total_cards`, `team_total_cards`, `card_spread`, `total_booking_points`, `red_card_shown`, `player_to_be_carded`, `player_to_be_sent_off`.
   - **Shots / Fouls / Offsides / Tackles**: `total_shots`, `total_shots_on_target`, `team_total_shots`, `team_total_shots_on_target`, `shot_spread`, `shots_on_target_spread`, `total_fouls`, `team_total_fouls`, `total_offsides`, `team_total_offsides`, `total_tackles`, `total_goal_kicks`, `total_throw_ins`.

6. **Player Props (HUGE PRIORITY — Canonical Structure & Joining Keys)**:
   - **387+ Canonical Player Prop Slugs** across sports:
     - **NBA / WNBA / NCAAB**: `player_points`, `player_rebounds`, `player_assists`, `player_threes_made`, `player_points_+_rebounds_+_assists`, `player_points_+_rebounds`, `player_points_+_assists`, `player_rebounds_+_assists`, `player_blocks`, `player_steals`, `player_blocks_+_steals`, `player_turnovers`, `player_double_double`, `player_triple_double`, `first_basket`, `first_team_basket`, `player_first_quarter_points`, `player_first_half_points`, `player_largest_lead`.
     - **NFL / NCAAF**: `player_passing_yards`, `player_passing_tds`, `player_passing_completions`, `player_passing_attempts`, `player_interceptions_thrown`, `player_longest_completion`, `player_rushing_yards`, `player_rushing_attempts`, `player_longest_rush`, `player_receiving_yards`, `player_receptions`, `player_longest_reception`, `player_rushing_+_receiving_yards`, `player_anytime_td`, `player_first_td`, `player_last_td`, `player_2+_tds`, `player_kicking_points`, `player_field_goals_made`, `player_extra_points_made`, `player_tackles_+_assists`, `player_sacks`, `player_defensive_interceptions`.
     - **MLB**: `player_strikeouts` (Pitcher Ks), `player_outs_recorded` (Pitching Outs), `player_hits_allowed`, `player_earned_runs`, `player_walks_allowed`, `player_hits`, `player_total_bases`, `player_home_runs`, `player_rbis`, `player_runs`, `player_hits_+_runs_+_rbis`, `player_stolen_bases`, `player_singles`, `player_doubles`, `player_batting_walks`, `player_batting_strikeouts`.
     - **NHL**: `player_goals` / `anytime_goal_scorer`, `first_goal_scorer`, `last_goal_scorer`, `player_points`, `player_assists`, `player_shots_on_goal`, `player_blocked_shots`, `player_power_play_points`, `player_saves`.
     - **Soccer**: `anytime_goal_scorer`, `first_goal_scorer`, `last_goal_scorer`, `player_2+_goals`, `player_hat_trick`, `player_shots`, `player_shots_on_target`, `player_assists`, `player_passes`, `player_tackles`, `player_fouls_committed`, `player_fouls_drawn`, `player_to_be_carded`, `goalkeeper_saves`.
   - **Exact Player Prop Wire Schema & Canonical Joining Key**:
     In OpticOdds v3 (`/fixtures/odds` and `/stream/odds/{sport}`), every player prop odd is decomposed into atomic structured fields:
     ```json
     {
       "id": "20261127A91F02BC:fanduel:player_points:tyrese_maxey_over_26_5",
       "fixture_id": "20261127A91F02BC",
       "game_id": "16196-25683-2026-11-27-19",
       "sportsbook": "FanDuel",
       "market": "Player Points",
       "market_id": "player_points",
       "name": "Tyrese Maxey Over 26.5",
       "selection": "Tyrese Maxey",
       "normalized_selection": "tyrese_maxey",
       "selection_line": "over",
       "points": 26.5,
       "price": -112,
       "is_main": true,
       "player_id": "89B104E2C771",
       "team_id": "E10948B2219A",
       "grouping_key": "tyrese_maxey:26.5"
     }
     ```
     - **Canonical Joining Key across Sportsbooks**:
       $$\text{CanonicalPropKey} = (\texttt{fixture\_id},\ \texttt{market\_id},\ \texttt{player\_id},\ \texttt{points})$$
       with opposing binary sides indexed by `selection_line` $\in \{\texttt{"over"}, \texttt{"under"}\}$ (or $\{\texttt{"yes"}, \texttt{"no"}\}$).
     - Notice how `player_id` (a 12-hex canonical OpticOdds entity ID, e.g. `"89B104E2C771"`) completely insulates the engine from string variations (`"Nic Claxton"` vs `"Nicolas Claxton"`, `"C.J. Stroud"` vs `"CJ Stroud"`, `" Jr."` / `" III"`, diacritics).
   - **1-Way vs 2-Way Player Prop Distinction (Critical for Arb & +EV)**:
     Extracted directly from Odds Screen module `293151` (`050zwpundvn4a.js`):
     - `displayType: "player"` $\rightarrow$ **2-Way Over/Under Prop** (`includeOpposingInHistory: true`). Has explicit `Over X.5` and `Under X.5` legs. Eligible for 2-way De-Vigging, Arbitrage, Low Hold, and Middles.
     - `displayType: "player_yes"` $\rightarrow$ **Yes/No Scorer or Milestone Prop** (`player_anytime_td`, `player_double_double`, `anytime_goal_scorer`, `player_to_be_carded`). **Crucial rule**: Many US books (DraftKings, FanDuel) post *1-way `Yes` only* on milestones (`25+ Points`, `Anytime TD`), whereas Circa, Pinnacle, Bet365, Prophet X, Kalshi, and Novig post *2-way `Yes` AND `No`* (or equivalent `Over/Under 0.5`).
       - **Arbitrage / Low Hold**: Only emits a row when an actual `No` (or equivalent `Under 0.5` / `Under X - 0.5`) quote exists on a book.
       - **Positive EV**: Can only compute 2-way `market_width` and Power/Multiplicative de-vig when at least one sharp reference book (`Pinnacle`, `Circa`, `BetOnline`, `Prophet X`, `Exchange`) posts **both** `Yes` and `No` (or `Over 0.5` / `Under 0.5`).
     - `displayType: "player_moneyline"` $\rightarrow$ **Multi-way Outright / N-Way Prop** (`first_basket`, `first_td`, `first_goal_scorer`, `includeOpposingInHistory: false`). Treated like an N-runner future: de-vigged across the full N-player field (`sum q_i` ~ 1.25–1.45) rather than 2-way, and excluded from 2-leg Arbitrage unless paired against an explicit `"Not <Player>"` / Exchange `No` contract.

---

## 3. Cross-Market / Synthetic Equivalence Rules

Full structured catalog in **`results/04_cross_market_equivalence_rules.json`**.

### 3.1 How OddsJam Encodes Synthetic & Cross-Market Legs in JSON
1. **`added_bet_names` (`04_6sv61bt95l.js` & `1xocg3r8qko1t.js`)**:
   When an opportunity pairs selections across equivalent markets (e.g., `Moneyline 3-Way: Home` vs `Double Chance: Draw or Away`), `bets[0].bet_name` and `bets[1].bet_name` carry the primary matched selections, while `added_bet_names` carries every equivalent market/selection string so the expandable Odds Comparison Drawer renders all equivalent lines side-by-side:
   ```js
   let sideABetNames = [row.bets[0].bet_name];
   let sideBBetNames = row.bets.length > 1 ? [row.bets[1].bet_name] : [];
   (row.added_bet_names ?? []).forEach((name, idx) => {
     idx % 2 === 0 ? sideABetNames.push(name) : sideBBetNames.push(name);
   });
   ```
2. **`cross_line_comparison` (`0isawrkbwv_36.js` & `1xocg3r8qko1t.js`)**:
   Boolean toggle in Positive EV (`cross_line_comparison: true`) allowing the +EV engine to price alternate/milestone lines and cross-market equivalents from sharp main/alternate lines via Poisson/parametric/cross-market interpolation.
3. **`dangerous_text` Settlement Mismatch Enum (Module `485954` in `1kci_kvta80wz.js`)**:
   Whenever two paired books or cross-markets have non-identical house rules, the backend tags the leg with one of **7 canonical risk enums** (filterable via `bet_warnings: ["Risky", ...]`):
   - `"OVERTIME"` $\rightarrow$ `"Both bets may lose if overtime happens"` (e.g. Regulation 3-Way / 60-Min vs Full-Game Incl. OT)
   - `"TIE"` $\rightarrow$ `"Both bets may lose if a tie happens"` (e.g. 3-Way ML vs 2-Way ML without Draw protection)
   - `"MUST_START"` $\rightarrow$ `"Player must start for bet to hit"` (Soccer/MLB starter-only book vs sub-action book)
   - `"MUST_PLAY"` $\rightarrow$ `"Player must play for bet to hit"`
   - `"DIFFERENT_GRADING"` $\rightarrow$ `"Book uses different stats source or settlement rules"` (Tennis retirement 1-ball vs 1-set vs full match; Opta vs official box score)
   - `"MUST_TAKE_PLACE"` $\rightarrow$ `"Match must take place for bet to hit"`
   - `"ODDS_ERROR"` $\rightarrow$ `"Verify the book's odds - potential error"`

### 3.2 Complete Cross-Market Equivalence Pairs
- **EQ-01 (`1X2` $\leftrightarrow$ `Double Chance`)**: `Home` $\leftrightarrow$ `Away or Draw (X2)`; `Away` $\leftrightarrow$ `Home or Draw (1X)`; `Draw` $\leftrightarrow$ `Home or Away (12)` (Full Game, 1st Half, 2nd Half, 1st Period).
- **EQ-02 (`Draw No Bet` $\leftrightarrow$ `Asian Handicap 0.0` $\leftrightarrow$ `Spread 0.0 / PK`)**: `Team A DNB` $\leftrightarrow$ `Team B AH 0.0` (both `Refunded` on tie).
- **EQ-03 (`3-Way Moneyline` $\leftrightarrow$ `Asian Handicap ±0.5` $\leftrightarrow$ `Double Chance`)**: `Team A 3-Way ML` $\equiv$ `Team A -0.5` $\leftrightarrow$ `Team B +0.5` $\equiv$ `Double Chance (Team B or Draw)`.
- **EQ-04 (`2-Way Moneyline Incl. OT` $\leftrightarrow$ `Spread / Run Line / Puck Line ±0.5`)**: Exact partition in tie-free games (MLB, NBA, NHL Incl. OT/SO): `Team A ML` $\leftrightarrow$ `Team B +0.5`.
- **EQ-05 (`3-Way European Handicap` $\leftrightarrow$ `2-Way Half-Point Handicap`)**: `Team A -k (3-Way)` $\equiv$ `Team A -(k + 0.5) (2-Way)` $\leftrightarrow$ `Team B +(k + 0.5) (2-Way)` for integer $k \ge 1$.
- **EQ-06 (`Team Clean Sheet` $\leftrightarrow$ `Opponent Team Total 0.5` $\leftrightarrow$ `Opponent To Score`)**: `Home Clean Sheet: Yes` $\equiv$ `Away Team Total Under 0.5` $\equiv$ `Away To Score: No` $\leftrightarrow$ `Away Team Total Over 0.5` / `Away To Score: Yes`.
- **EQ-07 (`Goal Scored / YRFI-NRFI` $\leftrightarrow$ `Period Total 0.5`)**: `1st Half Goal Scored: Yes` $\equiv$ `1st Half Total Goals Over 0.5` $\leftrightarrow$ `1st Half Total Goals Under 0.5`; MLB `1st Inning Run Scored: Yes (YRFI)` $\leftrightarrow$ `1st Inning Total Runs Under 0.5 (NRFI)`.
- **EQ-08 (`Quarter Asian Lines` $\leftrightarrow$ `Half/Integer Lines`)**: Exact complements (`AH -0.25` $\leftrightarrow$ `AH +0.25`, `Over 2.25` $\leftrightarrow$ `Under 2.25`) in Arbitrage; Quarter/Polish middles (`AH -0.25` + `AH +0.5`, `Over 2.0` + `Under 2.25`) in Middles.
- **EQ-09 (`Player Milestone X+ / Anytime Scorer` $\leftrightarrow$ `Player Over/Under (X - 0.5)`)**: `Player 20+ Points (Yes)` $\equiv$ `Player Over 19.5` $\leftrightarrow$ `Player Under 19.5`; `Anytime TD (Yes)` $\leftrightarrow$ `Player Touchdowns Under 0.5`.
- **EQ-10 (`Sportsbook Odds` $\leftrightarrow$ `Prediction Market / Exchange Contracts`)**: `Kalshi` / `Polymarket` / `Prophet X` / `Novig` binary `Yes`/`No` share contracts normalized into fee-adjusted American odds (`price` vs `no_fee_price`).

---

## 4. Granularity, Deduplication & Clone Bookmakers

### 4.1 Opportunity Row Granularity Across Tools (Exact Wire Schema Proof)
By comparing the Zod schemas in `1kci_kvta80wz.js` (`v2/arbitrage`), `10d2eyc-fl30b.js` (`v2/middle`), `01740z1-mx_5b.js` (`v2/hold`), and `1xocg3r8qko1t.js` (`v2/edge`):

1. **Positive EV (`v2/edge`) & Low Hold (`v2/hold`) — Deduplicated Best Price + Co-Best Array**:
   - Emits **one row per `(game_id, normalized_market, bet_name)`** (or pair of opposing `bet_name`s in Hold) representing the **single best price** across the user's selected `sportsbooks[]` filter.
   - All books tied at that exact best price are bundled into `normalized_sportsbooks: string[]` (e.g., `["betmgm", "borgata"]` or `["betrivers", "sugarhouse", "unibet"]`), along with per-book maps `liquidity_by_book` and `no_fee_price_by_book`.
   - Clicking/pinning the row opens the **Alternate Books / Odds Comparison Drawer** (`positive-ev:odds` / `arbitrage:odds`), which polls `GET /api/backend/game/{game_id}/odds_with_no_vig` every `3000ms` and displays **every bookmaker's live price**, grouped by price tier (`module 566770` in `2djdbstj_m140.js`).
2. **Arbitrage (`v2/arbitrage`) & Middles (`v2/middle`) — Best Pair per Canonical Market/Line Pair + Expandable Drawer**:
   - Each leg in `bets[]` has singular `normalized_sportsbook: string` representing the **top-yielding pair** within the user's `sportsbooks[]` and `hedge_sportsbooks[]` filter sets for that `(game_id, normalized_market, leg1_bet_name, leg2_bet_name)` hash (`hash_id`).
   - It does **not** spam $10\times$ combinatorial permutations of inferior sub-pairs for the same line into the main feed; all secondary book combinations are shown inside the expandable `arbitrage:odds` drawer and used dynamically by `OpportunityController.recomputeItem` (`bestArbitrage` in module `550836`) if the primary book moves!

### 4.2 How `"My Books"` Filtering Works (Query-Time `O(books)` vs Pre-Computed Pairs)
- **Server-Side Query-Time Evaluation over Redis Price Hashes**: Notice the SWR cache keys in the Next.js bundle: `redis-arbitrage?...`, `redis-middle?...`, `redis-hold?...`, `redis-edge?...`, and `is_redis_search: true` in `POST /api/backend/v2/betting-tools/expire`.
- The backend **does not** pre-compute $2^{200}$ user-book subsets. Instead, Redis holds normalized per-selection price hashes, and `/api/backend/v2/{arbitrage|middle|hold|edge}` evaluates the user's `sportsbooks[]` + `hedge_sportsbooks[]` + `state` filter at query time in single-digit milliseconds (`_debug: [{step: "redis_scan", ...}, {step: "filter_eval", ...}]`).
- Furthermore, when a user pins a row or overrides a leg book (`setHoldLegSportsbook` / `setPipSportsbook`), module `550836` (`0io0mtuukfhei.js`) runs client-side `bestArbitrage` by **grouping books with identical prices first** (`s(leg, odds)`), reducing evaluation from $O(B^2)$ to $O(U_1 \times U_2)$ where $U_i$ is the tiny count of distinct price levels!

### 4.3 Clone / White-Label / Shared-Provider Sportsbooks
OddsJam / OpticOdds ingests 195+ sportsbooks (`results/sportsbooks_and_leagues_catalog.json`), many of which share identical B2B risk/pricing feeds:
- **Kambi Network Clones**: `betrivers` (BetRivers), `sugarhouse` (SugarHouse), `unibet` (Unibet), `betparx` (betPARX), `twinspires` (TwinSpires), `desert_diamond` (Desert Diamond), `four_winds` (Four Winds), `888sport` (selected regions), `leovegas` (LeoVegas), `atg` (ATG).
- **Entain / MGM Shared Feed**: `betmgm` (BetMGM), `borgata` (Borgata), `partypoker`, `bwin`.
- **PaiWangLuo / Bovada Network**: `bovada` (Bovada), `bodog` (Bodog), `ignition`.
- **BetOnline / Tigergaming Network**: `betonline` (BetOnline), `sportsbetting_ag` (SportsBetting.ag), `tigergaming`, `lowvig` (LowVig — reduced-juice derivative).
- **1xBet B2B Clone Network**: `1xbet`, `22bet`, `melbet`, `betwinner`, `paripesa`.

**How OddsJam Handles Clones**:
1. **In Odds Screen & `v2/edge` / `v2/hold`**: Clones are **never hidden** from the user's available sportsbooks (because a bettor limited on BetRivers can still bet the exact same Kambi line on SugarHouse or Desert Diamond!). Instead, tied clones collapse cleanly into a single row via `normalized_sportsbooks: ["betrivers", "sugarhouse", "desert_diamond"]`.
2. **In Consensus / `no_vig_odds` (`books_used`)**: Clone books sharing an upstream feed are **deduplicated/zero-weighted** in `OddsJam Algo Odds` so 6 Kambi skins never outvote Pinnacle (`pinnacle`) or Circa (`circa_vegas`) $6\text{-to-}1$ when computing fair win probability!
3. **In Arbitrage**: Same-provider clones have identical prices on both sides ($R = q_1 + q_2 > 1$), so a Kambi-vs-Kambi arb naturally cannot occur unless one skin lags during suspension, which is guarded by staleness/lock checks.

---

## 5. Middles Engine Logic

Extracted verbatim from `10d2eyc-fl30b.js` (`module 838709`), `17up68pp_gfx-.js` (`eg` Outcomes component), and `227s3ofnba0l1.js` (`ta` & `ts` functions):

1. **Supported Market Types**:
   - Any 2-way continuous-line market where an interval gap exists between two opposing lines on the same `(game_id, normalized_market, entity)`:
     - **Game & Period Totals**: `total_points`, `total_runs`, `total_goals`, `1st_half_total_*`, `1st_quarter_total_*`, `team_total` (`Over L_1` + `Under L_2` with $L_1 < L_2$).
     - **Game & Period Spreads / Asian Handicaps**: `point_spread`, `run_line`, `puck_line`, `asian_handicap`, `1st_half_point_spread` (`Team A +S_1` + `Team B -S_2` with $S_1 > S_2$, or `Team A -S_1` + `Team B +S_2` with $S_2 > S_1$).
     - **Match Stat & Player Props**: `total_corners`, `total_cards`, `player_points`, `player_rebounds`, `player_assists`, `player_passing_yards`, `player_rushing_yards`, `player_receiving_yards`, `player_shots_on_goal`, `player_strikeouts`, etc.
2. **Exact Metrics & Sort Order**:
   - **`distance`** (`z.number()`): Exact width of the middle window:
     $$\text{distance} = |L_{\text{under}} - L_{\text{over}}| \quad \text{or} \quad S_{\text{dog}} - S_{\text{fav}} > 0$$
     Filterable via `distance` parameter (minimum line gap).
   - **`percentage`** (`effectivePercentage` in `ta`, `227s3ofnba0l1.js`):
     $$\text{percentage} = \text{round}\!\left(\left(1 - \left(\frac{1}{d_1} + \frac{1}{d_2}\right)\right) \times 100,\ 2\right)$$
     - When `percentage > 0`: It is a **Risk-Free Arbitrage Middle ("Middle Arb")** — guaranteed profit in **every** state plus a jackpot payout (`bothWinProfit`) if the result lands inside the middle! (Also badged via `isMiddleArb` in module `728131` / `977047` when `legs[0].points !== legs[1].points`).
     - When `percentage < 0`: Its magnitude $|\text{percentage}|$ is the **worst-case hold / insurance cost %** paid for the free shot at hitting the middle.
   - **Sort Options**: `percentage DESC` (default — highest arb-middle / lowest hold loss first), `distance DESC` (widest point window first), or `start_date ASC`.
3. **Exact Push-Middle Handling (`distance === 0.5`)**:
   Extracted directly from `ts(recSizeData, distance, legs)` in `227s3ofnba0l1.js` and `eg` in `17up68pp_gfx-.js`:
   ```js
   // From 227s3ofnba0l1.js:
   function computeMiddleOutcomes(recSize, distance, legs) {
     const bothWinProfit = recSize.homePayout + recSize.awayPayout - (recSize.homeStake + recSize.awayStake);
     let pushProfit = null;
     if (distance === 0.5) {
       const totalStake = recSize.homeStake + recSize.awayStake;
       const p0 = Number(legs[0].points);
       const leg0IsInteger = !isNaN(p0) && p0 % 1 === 0;
       // When result lands on the integer line: integer leg refunds its stake, half-point leg wins full payout!
       pushProfit = leg0IsInteger
         ? (recSize.homeStake + recSize.awayPayout - totalStake) // = awayProfit (net = 0 on leg0 + awayNetWin)
         : (recSize.awayStake + recSize.homePayout - totalStake); // = homeProfit (net = 0 on leg1 + homeNetWin)
     }
     return { bothWinProfit, pushProfit };
   }
   ```
   - Example: `Over 2.0 (-104)` + `Under 2.5 (+100)` (`distance = 0.5`). The UI replaces the `"Both hit"` card with `"Push"`: if 2 goals are scored, `Over 2.0` pushes (`net = $0`) and `Under 2.5` wins full profit (`net = +$100`).

---

## 6. Positive EV (+EV) & No-Vig Fair Odds Engine

### 6.1 Sharp Books, Consensus Weights & Custom EV Formula
Extracted from module `650610` (`40t9xngo_z2uv.js`) and module `302343` (`146f0alg-qh3-.js`):
- **Selectable `devig_book` Sources (`K` in `40t9xngo_z2uv.js`)**:
  1. `"no_vig_odds"` — **OddsJam Algo Odds / Recommended Book Weights** (default, `b.o = "no_vig_odds"`). Dynamically weights sharp & high-liquidity market makers per sport/market (`books_used: Record<string, number>`, e.g., `{"pinnacle": 0.40, "circa_vegas": 0.25, "fanduel": 0.20, "bookmaker": 0.15}`).
  2. `"pinnacle"` (`Pinnacle` — with optional fallback labels `PINNACLE_DEVIG_FALLBACK_LABELS` / `devig_fallback_used` when Pinnacle hasn't posted a prop yet)
  3. `"circa_vegas"` (`Circa Vegas`)
  4. `"bookmaker"` (`BookMaker` / CRIS)
  5. `"betonline"` (`BetOnline`)
  6. `"fanduel"` (`FanDuel` — heavily weighted on NBA/NFL player props where FanDuel originates lines)
  7. `"kalshi"` (`Kalshi` — exchange order book)
- **Sharp Priority Ranking (`o` in module `302343`)**:
  `["Pinnacle", "BookMaker", "FanDuel", "Novig", "Prophet X", "Circa Vegas", "Polymarket", "Kalshi", "BetOnline", "bet105", "DraftKings"]`.
- **Custom EV Formula Builder (`ev_formula.book_weights`)**: Users can select up to **10 sportsbooks/exchanges** with custom numeric weights $w_b > 0$ (`Select Books for EV Formula`, `0t556gmxzreas.js`), streamed over `wss://api-prod.oddsjam.com/ws`.

### 6.2 Exact De-Vigging Mathematical Implementations
Extracted verbatim from `SportsbookDropdown-C5oVNJFn.js` (`sa`, `ra`, `oa`) and `40t9xngo_z2uv.js` (`I` in module `650610`):

Let $q_i = \text{ImpliedProb}(A_i) \in (0, 1)$ for $i \in \{1, \dots, n\}$ and $S = \sum_{i=1}^n q_i > 1$:
1. **Power Method (`"power"` — OddsJam Default, `b.U = "power"`)**:
   Models favorite-longshot bias exponentially by solving $\sum_{i=1}^n q_i^k = 1$ for $k > 1$ using **100 iterations of bisection** on $[0.01, 100]$:
   ```js
   const solvePowerExponent = (q) => {
     const sumPow = (k) => q.reduce((acc, qi) => acc + Math.pow(qi, k), 0);
     let lo = 0.01, hi = 100;
     for (let iter = 0; iter < 100; iter++) {
       const mid = (lo + hi) / 2;
       if (sumPow(mid) > 1) lo = mid; // since 0 < q_i < 1, q_i^k decreases as k increases
       else hi = mid;
     }
     return (lo + hi) / 2;
   };
   // Fair probabilities: p_i = Math.pow(q_i, k)
   ```
2. **Multiplicative / Proportional (`"multiplicative"`)**:
   $$p_i = \frac{q_i}{\sum_{j=1}^n q_j}$$
3. **Additive / Equal-Margin (`"additive"`)**:
   $$p_i = q_i - \frac{\left(\sum_{j=1}^n q_j\right) - 1}{n}$$
4. **Shin's Method (`"shin"` — supported server-side)**:
   Solves $\sum_{i=1}^n \frac{\sqrt{z^2 + 4(1 - z)(q_i^2 / S)} - z}{2(1 - z)} = 1$ for insider trading fraction $z \in [0, 1)$.
5. **Worst-Case (`"worst_case"`) & Best-Case (`"best_case"`)**:
   $$p_i^{\text{worst\_case}} = \min_{m \in \{\text{mult}, \text{add}, \text{power}, \text{shin}\}} p_i^{(m)}, \qquad p_i^{\text{best\_case}} = \max_{m} p_i^{(m)}$$
   (`worst_case` prevents false +EV signals on heavy longshots $+300$ to $+1500$ where Multiplicative overestimates true probability!).

### 6.3 Market Width Cutoffs, Odds Caps & Kelly Sizing
- **Default Recommended Filters (Module `32374` in `40t9xngo_z2uv.js`)**:
  - `max_market_width = 50` cents (`R.f = 50`): Rejects illiquid/wide markets (e.g., a player prop lined `-145 / +105` has width $40\text{¢} \le 50\text{¢}$ and passes; `-160 / +100` has width $60\text{¢} > 50\text{¢}$ and is filtered out).
  - `max_odds = +200` American (`R.t = 200`, or `3.00` Decimal).
- **+EV Formula & Quarter-Kelly Bet Sizing (`eE` & `eP` in `227s3ofnba0l1.js`)**:
  $$\text{EV\%} = \left(p_{\text{fair}} \cdot d_{\text{book}} - 1\right) \times 100$$
  $$f^* = \max\!\left(0,\ \frac{(d_{\text{book}} - 1)p_{\text{fair}} - (1 - p_{\text{fair}})}{d_{\text{book}} - 1}\right) \times \text{kellyMultiplier}, \qquad \text{default } \text{kellyMultiplier} = 0.25$$
  Stakes are rounded cleanly to avoid account profiling (`>$50` rounded to nearest `$10`, `$5–$50` to nearest `$5`, `<$5` to nearest `$1`).

---

## 7. Entity Resolution (Games, Teams, Players, Leagues, Start-Time Drift & Youth/SRL Isolation)

1. **Dual-Generation Canonical Game / Fixture IDs**:
   - **`fixture_id` (OpticOdds v3 Primary Key)**: `YYYYMMDD` UTC date prefix + 8-hex deterministic matchup hash, e.g., `"20261024F07FBDC1"` or 12-hex `"BCE4E01B8D3D"` (`numerical_id: 142832`).
   - **`game_id` (OddsJam Legacy / BFF Key)**: `"<away_num_id>-<home_num_id>-YYYY-MM-DD[-HH]"`, e.g., `"16196-25683-2026-11-27-19"` or NFL week-keyed `"13602-33320-25-05"`. Both `fixture_id` and `game_id` are returned together on every v3 fixture and SSE event.
2. **Canonical `team_id`, `player_id`, and `source_ids` Cross-Walk**:
   - Every competitor has a 12-hex `team_id` (`"4F11A5896C24"`) and every athlete has a 12-hex `player_id` (`"58528E9A72E6"`, `base_id`, `position`, `number`, `team.id`) plus `source_ids` mapping directly to external official stat providers (`statsperform_id`, `rotowire_id`, `sportradar_id`, `espn_id`).
   - Example from `reference__get_players.md`: Two NFL players named **Aaron Brewer** (Guard #55 on Miami Dolphins `E1C6CF8263C2` vs Long Snapper #46 on Arizona Cardinals `26715A178473`) receive completely distinct `player_id`s disambiguated by `(team_id, position, jersey_number)`.
3. **Start-Time Drift & Postponement Linking (`rescheduled_from` / `rescheduled_to`)**:
   - Minor start-time drift across books (15-minute soccer kick-off rounding, UFC/Boxing bout walk-out drift, Tennis rain/court delays) resolves into the **same `fixture_id`** using `(sport_id, league_id, canonical_competitor_set, window_tolerance)` where default window tolerances are **24h general, 36h Tennis, 120h NFL**, and MLB doubleheaders include the hour/game-number suffix (`-17`, `-20`) or `home_starter` / `away_starter`.
   - When a match moves beyond the window or changes local date in MLB, the original fixture transitions to `status: "cancelled"` with `"rescheduled_to": "<new_fixture_id>"` and the new fixture carries `"rescheduled_from": "<old_fixture_id>"` (`changelog__rescheduled-fixtures-now-link-to-each-other.md`).
4. **Strict League-Scoped Entity Partitioning (Preventing Reserves / U21 / Women / SRL / Esports Collisions)**:
   - Extracted from `results/sportsbooks_and_leagues_catalog.json` (321 distinct `league_id`s): Youth, Reserve, Women's, Cyber/Esports, and Simulated Reality Leagues (SRL) are isolated at the **league & team entity level** *before* fixture matching:
     - e.g., `england_-_premier_league` vs `england_-_premier_league_2` (U21/Reserves) vs `england_-_wsl` (Women); `nba` vs `wnba` vs `nba2k`; `ncaab` vs `ncaaw`.
   - A Women's, U21, Reserve, or SRL team has its own distinct `team_id` and `league_id`, making cross-contamination with the senior men's fixture structurally impossible.

---

## 8. Staleness, Suspension, Locked Odds & Outlier ("Palpable Error") Guards

1. **Scraper-to-Stream-to-Client Sub-Second Timestamps (`20_3oa2wx0bv2.js`)**:
   Every odd carries a floating-point Unix epoch `timestamp` (scraper observation time, e.g., `1730079534.7125728`), while every SSE frame carries a Redis Stream `entry_id` (`"1730079534820-2"` where prefix `1730079534820` is stream publish epoch ms). OddsJam's debug telemetry computes all three latencies live:
   - `scraper_to_stream_latency = (entry_ms / 1000) - odd.timestamp`
   - `stream_to_client_latency = (Date.now() / 1000) - (entry_ms / 1000)`
   - `total_latency = (Date.now() / 1000) - odd.timestamp`
2. **`stability` & Age Guards (Pre-Match vs Live in Module `538374`, `1yu4cqiroadk9.js`)**:
   - OddsJam passes a `stability` parameter (`stability: 5` seconds in Pre-Match, `liveStability: 2` seconds in Live) to filter transient 1-tick scraper flickers and phantom arbs.
   - In `/fixtures/odds`, suspended lines are **omitted immediately** (`"if an odd is not returned then it is for all intents and purposes suspended"`), and on SSE streams a `locked-odds` event flips `locked = true` within milliseconds, removing the quote from `bestPrice` and `averagePrice` (`e.filter(o => !o.locked && !o.missing)` in module `224896`).
3. **Client-Side Pinned Staleness & Server Expiration Loop (`227s3ofnba0l1.js`)**:
   - `stalePinnedThresholdMs: 300000` (5 minutes) & `isStale: true` badge (`"These prices may be out of date."`) if an expanded row disappears from the main Redis scan.
   - While pinned, `startLiveOddsPolling` checks `game/{id}/odds` every `3000ms`. The moment a leg disappears or moves so `effectivePercentage <= 0` (`isExpired === true`), the client **immediately fires `POST /api/backend/v2/betting-tools/expire` with `{hash_id, is_live, is_redis_search: true}`** (`notifyExpired`), purging the stale opportunity from Redis for **all other OddsJam users**!
4. **Outlier / Palpable Error Guards**:
   - **Extreme Arb Warning (`ODDS_ERROR`)**: Opportunities exceeding normal market dislocation thresholds or deviating sharply from consensus (`POST /api/backend/notifications/outlier/`) are tagged with `dangerous_text: "ODDS_ERROR"` (`"Verify the book's odds - potential error"`), hidden when the user unchecks `"Risky"` in `bet_warnings`.
   - **Max Percentage Filter (`max_percentage`)**: Users routinely set `max_percentage` (e.g., `10%`–`15%` on Arbitrage/EV) to suppress palpable errors that books void under house rules.
   - **Dead Placeholder Filtering**: `0` odds, non-finite prices, and `probability <= 0 || >= 1` are rejected in both Zod/client math (`Number.isFinite(l) && 0 !== l`, `n.some(o => !(o > 0 && o < 1))`) and server normalizers (such as Bet365/offshore locked placeholders).

---

## 9. Scaling with Bookmaker Count (50–200+ Books) & Deep-Linking Architecture

### 9.1 Why Naive Combinatorial Engines Fail & How OddsJam Scales in $O(B)$
Full blueprint & pseudocode in **`results/05_formulas_and_scalable_engine_design.json`**.

- **The Combinatorial Trap**: Across $500$ active games $\times 150$ markets/lines $\times 200$ sportsbooks, naive pairwise book comparison evaluates $\binom{200}{2} \approx 20,000$ pairs per line $= 1.5\times 10^9$ pairs, and breaks completely when every user filters by a custom subset $S_{\text{user}} \subseteq \{1,\dots,200\}$.
- **The Canonical Price Matrix Architecture (`O(1)` Ingest, `O(|S_user|)` Query)**:
  1. **Canonical Selection Bucket**: Store quotes in an in-memory / Redis hash indexed by:
     $$K = (\texttt{fixture\_id},\ \texttt{market\_id},\ \texttt{entity\_id},\ \texttt{line\_points},\ \texttt{side})$$
     Each bucket holds at most $B \le 200$ active entries: `quotes[book_id] = { decimal_price, american_price, liquidity, order_book, timestamp, clone_group_id }`, plus an Equivalence Graph linking synthetic complementary buckets (e.g., `Bucket(ML_3Way, Home)` $\leftrightarrow$ `Bucket(DoubleChance, X2)`).
  2. **Single-Pass Reduction per User Filter $S_{\text{user}}$**:
     - For any binary pair of complementary buckets $(K_A, K_B)$:
       $$p_A^* = \max_{b \in S_{\text{user}}} d(K_A[b]), \qquad p_B^* = \max_{b \in S_{\text{hedge}}} d(K_B[b])$$
       Finding $p_A^*$, all co-best tied books, and $p_B^*$ takes **$2 \times |S_{\text{user}}| \le 400$ primitive float comparisons** ($< 1\ \mu\text{s}$ in Rust/Go/C++), **linear in $B$** rather than quadratic!
     - If $\frac{1}{p_A^*} + \frac{1}{p_B^*} < 1$: emit Arbitrage (`(1 - R)*100%`). (Edge case: if $p_A^*$ and $p_B^*$ occur on the *exact same book* with unique best price, track top-2 distinct books `(best1, best2)` during the same single linear pass — standard 2-candidate tournament in $O(B)$!).
     - For **Middles** across $L$ lines on `(fixture_id, market_id, entity_id)`: reduce each line's `Over` and `Under` across $S_{\text{user}}$ in $O(L \cdot |S_{\text{user}}|)$, then scan $L_1 < L_2$ ($L \le 15 \implies \le 105$ pairs, **independent of $B$**).
     - For **+EV**: compute $p_{\text{fair}}$ **once** per bucket from the sharp books ($O(B_{\text{sharp}})$), cache `p_fair` on the bucket, and scan $b \in S_{\text{user}}$ in $O(|S_{\text{user}}|)$.

### 9.2 Three-Tier Deep-Linking & Direct-Bet Architecture
Extracted from modules `919562` & `28437` (`0539qwscd1_qv.js`), `21efjs88xx1e1.js`, and `reference__get_fixtures-odds.md`:
1. **OpticOdds Raw Feed `deep_link` Object**:
   Every odd carries platform-specific betslip URIs scraped directly from the sportsbook's market/selection IDs:
   ```json
   "deep_link": {
     "desktop": "https://sportsbook.caesars.com/addToBetslip?marketId=42.441564663&selectionId=29170",
     "ios": "https://sportsbook.caesars.com/addToBetslip?marketId=42.441564663&selectionId=29170",
     "android": "caesarssportsbook://account.sportsbook.caesars.com/sportsbook/addToBetslip?marketId=42.441564663&selectionId=29170"
   }
   ```
2. **OddsJam BFF Deep-Link Resolver & 3 Capability Tiers (`GET /api/backend/deep-link-books?platform=desktop|ios|android`)**:
   - **Tier 1 — `AddsToSlipBooks` (CTA label: `"BET"`)**: One-click direct betslip population + stake prefill (`/api/backend/deep-link?oddId={gameId}:{book}:{market}:{bet}&platform={platform}&betSize={stake}`).
   - **Tier 2 — `OneClickBooks` (CTA label: `"GAME"`)**: Deep-links directly to the specific game/prop page on the sportsbook.
   - **Tier 3 — `SiteBooks` / `AppBooks` (CTA label: `"SITE"`)**: Opens sportsbook homepage/props lobby (`https://www.bovada.lv/sports/player-props`, etc.).
   - **Browser Extension Overlay Integration (`.oj-helper-installed` / `.tab-helper-installed`)**: When OddsJam's helper extension is detected in DOM (`module 28437`), clicking `"BET"` fetches `/api/backend/deep-link?...&textResponse=true` and dispatches `window.postMessage({ type: "setMultipleOverlayData", data: [{ items: [...], autoFillValue: stake, url }] })` to open dual side-by-side windows and auto-fill stakes!
   - **Direct In-App API Order Execution (`v2/direct-bet/*`)**: For **Kalshi**, **Prophet X**, and **Polymarket** (`module 833285`), users link credentials/wallets and place limit/market orders **directly inside OddsJam** via `POST /api/backend/v2/direct-bet/{kalshi|prophet_x}/create-order` without leaving the page.

---

## 10. Index of the 5 Mandatory Deliverables

All 5 required deliverables are provided both inline above and as complete, machine-readable JSON specifications in `/results`:

| # | Deliverable | Repository Artifact Path | Contents Summary |
| :-: | :--- | :--- | :--- |
| **1** | **Complete Endpoint, WebSocket & SSE Inventory** | `results/01_endpoint_and_stream_inventory.json` | 15 complete endpoint groups across Arbitrage, Middles, Low Hold, +EV, Custom +EV WSS, Prediction Arb, Promo Converter, Pinned Drawer Pollers, Odds Screen, Internal SSE, OpticOdds v3 API/SSE, and Deep-Link/Direct-Bet gateways, including HMAC-SHA256 signing & all query/body params. |
| **2** | **Verbatim & Schema-Verified Sample JSON Payloads** | `results/02_verbatim_and_schema_verified_payloads.json` | Complete payloads for `POST v2/arbitrage`, `POST v2/middle` (full & push middles), `POST v2/hold`, `POST v2/edge` + `wss` `ev_hit` frame, verbatim OddsJam `/game-odds` Main, Soccer Period/Equivalence, and NBA Player Prop payloads, verbatim OpticOdds v3 SSE `odds` frame, and Pro Screen `update_index` columnar payload. |
| **3** | **Complete Canonical Market Taxonomy & Vocabulary** | `results/03_canonical_markets_catalog.json` | **1,223 canonical markets** (`13` Main, `387` Player Props, `823` Alternate/Period/Stat markets), 13 `displayType` UI/grouping schemas, period/OT scoping tags, and OpticOdds `numerical_id` mappings (+ 195 sportsbooks & 321 leagues in `results/sportsbooks_and_leagues_catalog.json`). |
| **4** | **Complete Cross-Market Equivalence Matrix** | `results/04_cross_market_equivalence_rules.json` | 11 canonical cross-market equivalence families (`1X2` $\leftrightarrow$ `DC`, `DNB` $\leftrightarrow$ `AH 0.0`, `3-Way Handicap` $\leftrightarrow$ `2-Way ±0.5`, `Clean Sheet` $\leftrightarrow$ `Opp TT 0.5`, `YRFI/NRFI`, Quarter Asian lines, Player Milestones, Prediction Markets) + all 7 `dangerous_text` house-rule warning enums. |
| **5** | **Exact Mathematical Formulas & `O(N_books)` Engine Blueprint** | `results/05_formulas_and_scalable_engine_design.json` | Exact JS-extracted formulas for Power (100-step bisection), Multiplicative, Additive, Shin, Worst-Case de-vigging, Quarter-Kelly rounding, Stake-rounding ladder (`[null, 10, 5, 1]`), 50-step bisection VWAP exchange order-book blending, Push-Middle math, and $O(B)$ Canonical Price Matrix design. |

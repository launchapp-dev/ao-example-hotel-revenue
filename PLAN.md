# Hotel Revenue Management Pipeline — Plan

## Overview

Daily revenue management pipeline for hotels — forecasts demand by room type and date, scrapes competitor pricing from OTA sites, calculates optimal room rates using revenue management principles, manages channel distribution strategy, and produces weekly performance reports.

- **Agents:** 5 (demand-forecaster, rate-scraper, rate-strategist, channel-manager, revenue-reporter)
- **Phases:** 10
- **Models:** claude-haiku-4-5 (fast data gathering), claude-sonnet-4-6 (analysis/strategy), claude-opus-4-6 (final rate approval)
- **Workflows:** 2 (daily-rate-optimization, weekly-performance-review)
- **MCP Servers:** filesystem, sequential-thinking, fetch, playwright
- **Schedules:** daily rate optimization (6 AM), weekly performance review (Monday 8 AM)

---

## Agents

| Agent | Model | Role |
|---|---|---|
| **demand-forecaster** | claude-sonnet-4-6 | Analyzes historical booking data, local events calendar, seasonality patterns to forecast occupancy by room type and date horizon (7/14/30 days) |
| **rate-scraper** | claude-haiku-4-5 | Scrapes competitor hotel rates from OTA sites via Playwright, fetches local event calendars, gathers market data |
| **rate-strategist** | claude-opus-4-6 | Core revenue brain — synthesizes demand forecast + competitor intel + current inventory to calculate optimal rates per room type, manages rate fences and overbooking strategy |
| **channel-manager** | claude-sonnet-4-6 | Distributes approved rates across channels (direct, OTA, corporate, group), applies channel-specific markups/restrictions, manages rate parity |
| **revenue-reporter** | claude-sonnet-4-6 | Generates daily rate recommendation summaries and weekly revenue performance reports with KPIs (RevPAR, ADR, occupancy, revenue vs budget) |

---

## Phase Pipeline

### Daily Rate Optimization Workflow

#### Phase 1: `load-booking-data` (command)
- **Script:** `scripts/load-booking-data.sh`
- **Action:** Reads current booking snapshot from `data/bookings/current.json`, historical data from `data/bookings/historical/`, writes consolidated dataset to `data/snapshots/today.json`
- **Timeout:** 60s

#### Phase 2: `forecast-demand` (agent: demand-forecaster)
- **Action:** Analyze booking pace, historical patterns, and event calendar:
  1. Read consolidated booking data from `data/snapshots/today.json`
  2. Read event calendar from `data/market/events.json`
  3. Read seasonality config from `config/seasonality.json`
  4. Calculate occupancy forecast by room type (standard, deluxe, suite, penthouse) for next 7/14/30 days
  5. Identify demand spikes (events, holidays, conventions)
  6. Estimate price elasticity per segment (leisure, business, group)
- **Output:** `data/forecasts/demand-forecast.json`
- **Capabilities:** mutates_state, writes_files

#### Phase 3: `scrape-competitors` (agent: rate-scraper)
- **Action:** Gather competitive intelligence:
  1. Use Playwright MCP to check competitor rates on OTA pages (configured in `config/competitors.json`)
  2. Use fetch MCP to pull local event calendar data
  3. Capture rate positioning relative to comp set
  4. Flag any competitor rate changes > 10% from yesterday
- **Output:** `data/market/competitor-rates.json`, `data/market/events-update.json`
- **Capabilities:** mutates_state, writes_files

#### Phase 4: `calculate-optimal-rates` (agent: rate-strategist)
- **Action:** Core revenue management calculation:
  1. Read demand forecast from `data/forecasts/demand-forecast.json`
  2. Read competitor rates from `data/market/competitor-rates.json`
  3. Read current rates from `data/rates/current-rates.json`
  4. Read rate boundaries from `config/rate-boundaries.json` (floor/ceiling per room type)
  5. Read overbooking config from `config/overbooking-policy.json`
  6. Apply revenue management logic:
     - If occupancy forecast > 85%: increase rates (demand-based pricing)
     - If occupancy forecast < 60%: decrease rates or add promotions
     - If competitor rates shifted significantly: adjust positioning
     - Calculate overbooking level based on historical no-show rate + cancellation rate
  7. Generate rate recommendations per room type × date × length-of-stay
  8. Apply rate fences (advance purchase, refundable vs non-refundable, minimum stay)
- **Output:** `data/rates/recommended-rates.json`
- **Decision Contract:**
  - Required fields: `verdict`, `reasoning`, `rate_changes_summary`, `revenue_impact_estimate`
  - Verdicts:
    - `increase` — demand strong, raise rates across most room types
    - `hold` — market stable, maintain current positioning
    - `decrease` — demand weak or competitive pressure, lower rates
    - `mixed` — different actions per room type or date range
- **Capabilities:** mutates_state, writes_files
- **Uses:** sequential-thinking MCP for multi-factor rate optimization

#### Phase 5: `review-rate-actions` (agent: rate-strategist)
- **Action:** Self-review of rate recommendations:
  1. Validate all rates fall within configured floor/ceiling boundaries
  2. Check rate parity rules (direct channel must be ≤ OTA rate)
  3. Verify no illogical inversions (suite cheaper than deluxe, etc.)
  4. Check overbooking levels don't exceed policy maximums
  5. Validate total revenue projection is within acceptable range vs budget
- **Decision Contract:**
  - Required fields: `verdict`, `reasoning`, `violations_found`
  - Verdicts:
    - `approve` — all checks pass, rates are ready for distribution
    - `rework` — issues found, send back for recalculation
    - `escalate` — unusual market conditions, flag for human review
- **Routing:**
  - `approve` → proceed to `distribute-rates`
  - `rework` → back to `calculate-optimal-rates`
  - `escalate` → proceed to `generate-daily-summary` with escalation flag

#### Phase 6: `distribute-rates` (agent: channel-manager)
- **Action:** Push approved rates to channel distribution files:
  1. Read approved rates from `data/rates/recommended-rates.json`
  2. Read channel config from `config/channels.json` (direct, Expedia, Booking.com, corporate, group)
  3. Apply channel-specific adjustments:
     - Direct: best rate (loyalty discount eligible)
     - OTA: +commission markup to maintain margin
     - Corporate: contracted rates (don't change unless contract period)
     - Group: block rates based on volume
  4. Write channel rate files to `data/distribution/`
  5. Log all rate changes to `data/audit/rate-change-log.json`
- **Output:** `data/distribution/{channel}-rates.json`
- **Capabilities:** mutates_state, writes_files, requires_commit

#### Phase 7: `generate-daily-summary` (agent: revenue-reporter)
- **Action:** Create daily rate recommendation summary:
  1. Read all rate outputs and decisions
  2. Calculate key metrics: projected RevPAR, ADR, occupancy, revenue
  3. Highlight significant changes from previous day
  4. Flag any escalations or anomalies
  5. Write summary report
- **Output:** `reports/daily/rate-summary-{date}.md`
- **Capabilities:** mutates_state, writes_files, requires_commit

### Weekly Performance Review Workflow

#### Phase 8: `aggregate-weekly-data` (command)
- **Script:** `scripts/aggregate-weekly.sh`
- **Action:** Consolidates daily snapshots, actual vs forecast comparisons, channel performance data into `data/weekly/performance-data.json`
- **Timeout:** 120s

#### Phase 9: `analyze-performance` (agent: revenue-reporter)
- **Action:** Deep analysis of weekly revenue performance:
  1. Compare actual occupancy vs forecast (accuracy tracking)
  2. Calculate realized RevPAR, ADR, occupancy vs budget and vs prior year
  3. Analyze channel mix and contribution
  4. Identify forecast misses and root causes
  5. Evaluate rate strategy effectiveness
  6. Recommend adjustments for next week
- **Output:** `data/weekly/analysis.json`
- **Uses:** sequential-thinking MCP for structured performance analysis

#### Phase 10: `generate-weekly-report` (agent: revenue-reporter)
- **Action:** Produce executive-ready weekly revenue report:
  1. Read analysis from phase 9
  2. Format as markdown report with KPI dashboard, charts description, trend analysis
  3. Include: RevPAR trend, ADR vs comp set, occupancy by room type, channel performance, forecast accuracy
  4. Add recommendations section for next week's strategy
- **Output:** `reports/weekly/revenue-report-{week}.md`
- **Capabilities:** mutates_state, writes_files, requires_commit

---

## MCP Servers

| Server | Purpose |
|---|---|
| `@modelcontextprotocol/server-filesystem` | Read/write all data files, configs, reports |
| `@modelcontextprotocol/server-sequential-thinking` | Structured reasoning for rate optimization and performance analysis |
| `@modelcontextprotocol/server-fetch` | Fetch event calendars, market data URLs |
| `@playwright/mcp` | Scrape competitor hotel rates from OTA websites |

---

## Directory Structure

```
workflows/hotel-revenue/
├── .ao/workflows/
│   ├── agents.yaml
│   ├── phases.yaml
│   ├── workflows.yaml
│   ├── mcp-servers.yaml
│   └── schedules.yaml
├── config/
│   ├── hotel-profile.json          # Hotel details (name, location, room types, total inventory)
│   ├── rate-boundaries.json        # Min/max rates per room type per season
│   ├── competitors.json            # Comp set hotels and their OTA URLs
│   ├── channels.json               # Distribution channels and markup rules
│   ├── seasonality.json            # High/low/shoulder season definitions
│   └── overbooking-policy.json     # Max overbooking % by room type
├── data/
│   ├── bookings/
│   │   ├── current.json            # Current on-the-books snapshot
│   │   └── historical/             # Past booking data by month
│   ├── snapshots/                  # Daily consolidated snapshots
│   ├── forecasts/                  # Demand forecasts
│   ├── market/
│   │   ├── competitor-rates.json   # Latest comp set rates
│   │   └── events.json             # Local events calendar
│   ├── rates/
│   │   ├── current-rates.json      # Active rates
│   │   └── recommended-rates.json  # Today's recommendations
│   ├── distribution/               # Channel-specific rate files
│   ├── weekly/                     # Weekly aggregated data
│   └── audit/                      # Rate change logs
├── reports/
│   ├── daily/                      # Daily rate summaries
│   └── weekly/                     # Weekly performance reports
├── scripts/
│   ├── load-booking-data.sh        # Consolidate booking snapshot
│   └── aggregate-weekly.sh         # Aggregate weekly performance data
├── PLAN.md
├── CLAUDE.md
└── README.md
```

---

## Sample Data Strategy

The example ships with realistic sample data for a fictional 200-room boutique hotel:
- **Hotel:** "The Meridian" — downtown location, 4 categories (Standard/Deluxe/Suite/Penthouse)
- **Comp set:** 4 fictional competitor hotels with plausible rate structures
- **Historical data:** 90 days of booking history with seasonal patterns
- **Events:** Local events calendar (conventions, sports, holidays) affecting demand
- **Current rates:** Baseline rate card with seasonal adjustments already applied

---

## Key AO Features Demonstrated

1. **Scheduled workflows** — daily at 6 AM (rate optimization) and weekly Monday 8 AM (performance review)
2. **Multi-agent pipeline** — 5 specialized agents with distinct models matched to task complexity
3. **Decision contracts** — rate action verdicts (increase/hold/decrease/mixed), review approval gate
4. **Rework loops** — rate review can send back to recalculation
5. **Command phases** — shell scripts for data loading and aggregation
6. **Real MCP servers** — Playwright for competitor scraping, fetch for market data, filesystem for all I/O
7. **Model variety** — Haiku for fast scraping, Sonnet for analysis, Opus for strategic decisions
8. **Audit trail** — all rate changes logged with timestamps and reasoning

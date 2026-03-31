# Hotel Revenue Management Pipeline

Autonomous hotel revenue management — daily demand forecasting, competitor rate scraping, optimal rate calculation, multi-channel distribution, and weekly performance reporting.

## Workflow Diagram

```
Daily Rate Optimization (6 AM daily)
─────────────────────────────────────────────────────────
  [load-booking-data]         ← command: consolidate booking snapshot
          │
          ▼
  [forecast-demand]           ← demand-forecaster (Sonnet): occupancy by room type, 7/14/30 days
          │
          ▼
  [scrape-competitors]        ← rate-scraper (Haiku): OTA prices via Playwright
          │
          ▼
  [calculate-optimal-rates]   ← rate-strategist (Opus): RevPAR-maximizing rate calc
          │
          ▼
  [review-rate-actions] ──────► rework ──► [calculate-optimal-rates]  (up to 2x)
          │                                                (max_rework_attempts: 2)
          │ approve
          │ escalate ──────────────────────────────────────────────────────┐
          ▼                                                                  │
  [distribute-rates]          ← channel-manager (Sonnet): push to channels  │
          │                                                                  │
          ▼                   ◄────────────────────────────────────────────┘
  [generate-daily-summary]    ← revenue-reporter (Sonnet): daily summary report
          │
          ▼
       ✓ done (auto-merge to main)


Weekly Performance Review (Monday 8 AM)
─────────────────────────────────────────────────────────
  [aggregate-weekly-data]     ← command: roll up 7 days of data
          │
          ▼
  [analyze-performance]       ← revenue-reporter (Sonnet): RevPAR, ADR, forecast accuracy
          │
          ▼
  [generate-weekly-report]    ← revenue-reporter (Sonnet): executive markdown report
          │
          ▼
       ✓ done (PR created → main)
```

## Quick Start

```bash
cd workflows/hotel-revenue
ao daemon start
```

Run on demand:
```bash
# Daily optimization
ao workflow run daily-rate-optimization

# Weekly report
ao workflow run weekly-performance-review
```

## Agents

| Agent | Model | Role |
|---|---|---|
| **demand-forecaster** | claude-sonnet-4-6 | Analyzes booking pace, seasonality, and events to forecast occupancy by room type (7/14/30 day horizons) |
| **rate-scraper** | claude-haiku-4-5 | Scrapes competitor rates from OTA websites via Playwright; pulls local event calendar |
| **rate-strategist** | claude-opus-4-6 | Core revenue brain — calculates optimal BAR, rate fences, and overbooking levels using demand + competitive intel |
| **channel-manager** | claude-sonnet-4-6 | Distributes approved rates across direct, OTA, corporate, and group channels with appropriate adjustments |
| **revenue-reporter** | claude-sonnet-4-6 | Generates daily rate summaries and weekly executive reports (RevPAR, ADR, occupancy, forecast accuracy) |

## AO Features Demonstrated

- **Scheduled workflows** — daily 6 AM rate optimization; weekly Monday 8 AM performance review
- **Multi-agent pipeline** — 5 specialized agents, each matched to task complexity
- **Model variety** — Haiku (fast scraping), Sonnet (analysis/reporting), Opus (strategic rate decisions)
- **Decision contracts** — rate action verdicts (increase/hold/decrease/mixed); review approval gate
- **Rework loops** — rate review bounces back to calculation if violations found (max 2 retries)
- **Escalation routing** — unusual market conditions bypass distribution and flow straight to reporting
- **Command phases** — shell scripts for data loading and weekly aggregation
- **Real MCP servers** — Playwright for OTA scraping, fetch for market data, sequential-thinking for optimization
- **Audit trail** — every rate change logged with timestamp and reasoning

## Requirements

### API Keys / Environment
None required for core pipeline — all data is file-based.

### Tools
- `npx` — runs MCP servers automatically on first use
- `@playwright/mcp` — installs Chromium automatically via `npx`

### MCP Servers (auto-installed via npx)
| Server | Purpose |
|---|---|
| `@modelcontextprotocol/server-filesystem` | Read/write all data files, configs, reports |
| `@modelcontextprotocol/server-sequential-thinking` | Structured reasoning for rate optimization |
| `@modelcontextprotocol/server-fetch` | Fetch event calendars and market data |
| `@playwright/mcp` | Scrape competitor hotel rates from OTA websites |

## Directory Structure

```
hotel-revenue/
├── .ao/workflows/          # AO pipeline configuration
├── config/                 # Hotel profile, rate boundaries, channel rules
│   ├── hotel-profile.json
│   ├── rate-boundaries.json
│   ├── competitors.json
│   ├── channels.json
│   ├── seasonality.json
│   └── overbooking-policy.json
├── data/
│   ├── bookings/           # Current and historical booking data
│   ├── snapshots/          # Daily consolidated snapshots
│   ├── forecasts/          # Demand forecast output
│   ├── market/             # Competitor rates, events calendar
│   ├── rates/              # Current and recommended rates
│   ├── distribution/       # Channel-specific rate files
│   ├── weekly/             # Weekly aggregated data and analysis
│   └── audit/              # Rate change audit log
├── reports/
│   ├── daily/              # Daily rate summary reports
│   └── weekly/             # Weekly executive reports
├── scripts/
│   ├── load-booking-data.sh
│   └── aggregate-weekly.sh
└── README.md
```

## Sample Hotel

The example ships with realistic data for **The Meridian** — a fictional 200-room downtown boutique hotel with four room categories (Standard, Deluxe, Suite, Penthouse) and a comp set of four competitor hotels.

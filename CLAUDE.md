# Hotel Revenue Management Pipeline — Agent Context

## What This Project Does

Autonomous revenue management for The Meridian, a 200-room boutique hotel. Two scheduled workflows run daily and weekly:

- **Daily (6 AM):** Load booking data → forecast demand → scrape competitor rates → calculate optimal rates → review/approve → distribute to channels → generate summary
- **Weekly (Monday 8 AM):** Aggregate weekly data → analyze performance → generate executive report

## File Map

| Path | What it contains |
|---|---|
| `config/hotel-profile.json` | Hotel metadata: name, location, room types, total inventory |
| `config/rate-boundaries.json` | Floor/ceiling rates per room type per season |
| `config/competitors.json` | Comp set hotels with OTA URL patterns for scraping |
| `config/channels.json` | Distribution channels, commission rates, markup rules |
| `config/seasonality.json` | Season definitions (high/shoulder/low) by date range |
| `config/overbooking-policy.json` | Max overbooking % by room type |
| `data/bookings/current.json` | Today's on-the-books snapshot (room type, date, pickup) |
| `data/bookings/historical/` | Past booking data by month (YYYY-MM.json) |
| `data/snapshots/today.json` | Consolidated snapshot written by load-booking-data phase |
| `data/forecasts/demand-forecast.json` | Output from demand-forecaster agent |
| `data/market/competitor-rates.json` | Latest competitive rates from scraper |
| `data/market/events.json` | Local events calendar affecting demand |
| `data/market/events-update.json` | Event updates discovered during scrape phase |
| `data/rates/current-rates.json` | Currently active rates (updated after each distribution) |
| `data/rates/recommended-rates.json` | Rate-strategist output awaiting distribution |
| `data/distribution/` | Channel-specific rate files (direct, ota, corporate, group) |
| `data/weekly/performance-data.json` | Aggregated weekly performance (written by script) |
| `data/weekly/analysis.json` | Performance analysis output from revenue-reporter |
| `data/audit/rate-change-log.json` | Immutable audit log of all rate changes |
| `reports/daily/` | Daily markdown summaries (rate-summary-YYYY-MM-DD.md) |
| `reports/weekly/` | Weekly executive reports (revenue-report-latest.md) |

## Key Business Rules

- **Rate hierarchy:** standard < deluxe < suite < penthouse — ALWAYS. Never invert.
- **Rate parity:** direct channel rate ≤ OTA rate. OTA rates include commission offset.
- **Rate floors/ceilings:** Never exceed bounds in `config/rate-boundaries.json`.
- **Overbooking cap:** Never exceed policy in `config/overbooking-policy.json`.
- **Rate shock prevention:** No single-day swing > 25% from current rates.
- **Audit trail:** Every rate change appended to `data/audit/rate-change-log.json`.

## Revenue Management Principles

- **RevPAR = Occupancy × ADR.** The goal is always to maximize RevPAR, not just occupancy.
- High demand (>85% forecast): raise rates, close discounts, increase overbooking.
- Soft demand (<60% forecast): lower BAR, open promotions, consider packages.
- Events create demand spikes — identify and price accordingly.
- Segment by price sensitivity: business travelers accept higher rates, leisure is elastic.

## Data Formats

### demand-forecast.json
```json
{
  "generated_at": "2026-03-30T06:05:00Z",
  "horizon_days": [7, 14, 30],
  "room_types": {
    "standard": {
      "7_day_occupancy": 0.82,
      "14_day_occupancy": 0.74,
      "30_day_occupancy": 0.68,
      "trend": "stable",
      "demand_drivers": ["Tech conference Mar 31", "Weekend leisure"],
      "elasticity": { "leisure": "high", "business": "low" }
    }
  }
}
```

### recommended-rates.json
```json
{
  "generated_at": "2026-03-30T06:20:00Z",
  "rates": [
    {
      "room_type": "standard",
      "date": "2026-03-31",
      "bar": 249,
      "advance_purchase": 212,
      "non_refundable": 199,
      "member_rate": 224,
      "overbooking_rooms": 3,
      "reasoning": "High demand from tech conference, competitor rates up 12%"
    }
  ]
}
```

### rate-change-log.json
```json
[
  {
    "timestamp": "2026-03-30T06:22:00Z",
    "room_type": "standard",
    "date": "2026-03-31",
    "channel": "direct",
    "old_rate": 219,
    "new_rate": 249,
    "pct_change": 13.7,
    "reason": "Demand-based increase — tech conference demand spike"
  }
]
```

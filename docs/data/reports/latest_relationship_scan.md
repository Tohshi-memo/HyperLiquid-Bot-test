# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T02:22:24.205217+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `88`

- Symbol pattern count: `8240`

## Conditions

- `news_risk_high`: News Risk is elevated.
- `macro_risk_high`: Macro Risk is elevated.
- `risk_on_high`: Risk-On score is elevated.
- `market_context_high`: Market Context is supportive.
- `polymarket_volume_spike`: Polymarket 24h volume z-score is elevated.
- `flow_alert_high`: Flow Alert score is elevated.
- `news_and_polymarket`: News Risk and Polymarket volume spike happen together.
- `risk_on_and_context`: Risk-On and Market Context are both supportive.
- `macro_and_flow`: Macro Risk and Flow Alert are elevated together.

## Top Patterns

- `market_context_high->equity_24h` score `3.1437` n `67` status `ready` deltaP `15.7702` edge `0.1765` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `2.436` n `67` status `ready` deltaP `31.7371` edge `0.03` maxDD `-2.4199`
- `market_context_high->fx_24h` score `0.5681` n `67` status `ready` deltaP `13.9019` edge `0.0068` maxDD `-0.4649`
- `market_context_high->index_24h` score `0.5661` n `67` status `ready` deltaP `13.166` edge `0.0121` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.3195` n `92` status `ready` deltaP `9.2554` edge `0.0014` maxDD `-0.1042`
- `market_context_high->fx_4h` score `0.0833` n `82` status `ready` deltaP `5.9451` edge `0.0069` maxDD `-0.1673`
- `market_context_high->commodity_1h` score `-0.3473` n `92` status `ready` deltaP `-1.0479` edge `0.0087` maxDD `-0.366`
- `market_context_high->metal_1h` score `-0.4751` n `92` status `ready` deltaP `-0.1497` edge `-0.0031` maxDD `-0.5449`
- `market_context_high->metal_24h` score `-0.7635` n `67` status `ready` deltaP `4.7341` edge `-0.0247` maxDD `-1.3792`
- `market_context_high->index_1h` score `-0.9022` n `92` status `ready` deltaP `-3.0721` edge `-0.0035` maxDD `-0.4295`
- `market_context_high->metal_4h` score `-1.0486` n `82` status `ready` deltaP `-1.5244` edge `-0.0036` maxDD `-0.5561`
- `market_context_high->equity_1h` score `-1.1517` n `92` status `ready` deltaP `-3.404` edge `-0.0319` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-2.0882` n `82` status `ready` deltaP `-22.561` edge `0.0172` maxDD `-1.0946`
- `market_context_high->index_4h` score `-2.4` n `82` status `ready` deltaP `-17.6829` edge `-0.015` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.7354` n `82` status `ready` deltaP `-10.5183` edge `-0.0769` maxDD `-6.9605`
- `market_context_high->crypto_major_1h` score `-3.5519` n `92` status `ready` deltaP `-9.2945` edge `-0.0352` maxDD `-13.2394`
- `market_context_high->crypto_major_4h` score `-4.3606` n `82` status `ready` deltaP `-5.0305` edge `-0.0484` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.535` n `92` status `ready` deltaP `-14.0979` edge `-0.1109` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-16.061` n `82` status `ready` deltaP `-22.4086` edge `-0.3897` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-19.3114` n `67` status `ready` deltaP `-27.8192` edge `-0.4065` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

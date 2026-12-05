# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T19:07:24.798860+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `3942`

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

- `market_context_high->unknown_4h` score `994.4387` n `51` status `ready` deltaP `3.6585` edge `82.8455` maxDD `0.0`
- `market_context_high->unknown_1h` score `242.4015` n `51` status `ready` deltaP `3.4137` edge `20.186` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `64.5898` n `51` status `ready` deltaP `66.4931` edge `4.9392` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `56.7137` n `51` status `ready` deltaP `64.2361` edge `4.2979` maxDD `0.0`
- `market_context_high->equity_24h` score `26.9259` n `51` status `ready` deltaP `35.7639` edge `2.0054` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `25.0303` n `51` status `ready` deltaP `51.7815` edge `1.7993` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `20.0151` n `51` status `ready` deltaP `47.4923` edge `1.4091` maxDD `-3.2901`
- `market_context_high->equity_4h` score `7.8051` n `51` status `ready` deltaP `33.7937` edge `0.453` maxDD `-1.229`
- `market_context_high->commodity_24h` score `6.1169` n `51` status `ready` deltaP `40.3595` edge `0.6075` maxDD `-3.3879`
- `market_context_high->index_24h` score `5.7156` n `51` status `ready` deltaP `36.2847` edge `0.2344` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `1.9972` n `51` status `ready` deltaP `11.0397` edge `0.3028` maxDD `-6.9613`
- `market_context_high->index_4h` score `1.8242` n `51` status `ready` deltaP `18.2389` edge `0.0581` maxDD `-0.214`
- `market_context_high->crypto_alt_1h` score `1.5572` n `51` status `ready` deltaP `7.8813` edge `0.2436` maxDD `-5.387`
- `market_context_high->commodity_4h` score `0.569` n `51` status `ready` deltaP `7.1198` edge `0.0762` maxDD `-1.0997`
- `market_context_high->fx_1h` score `0.3275` n `51` status `ready` deltaP `8.1807` edge `0.0011` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.3351` n `51` status `ready` deltaP `7.9717` edge `-0.0107` maxDD `-1.2965`
- `market_context_high->commodity_1h` score `-0.5038` n `51` status `ready` deltaP `-0.3963` edge `-0.0058` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.5436` n `51` status `ready` deltaP `-0.6516` edge `0.0041` maxDD `-0.2714`
- `market_context_high->equity_1h` score `-0.6227` n `51` status `ready` deltaP `-2.1486` edge `0.0184` maxDD `-3.0464`
- `market_context_high->fx_24h` score `-0.785` n `51` status `ready` deltaP `9.3852` edge `0.0121` maxDD `-5.0243`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

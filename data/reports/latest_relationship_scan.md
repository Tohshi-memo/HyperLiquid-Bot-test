# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T21:37:25.624455+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `3973`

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

- `market_context_high->unknown_4h` score `981.7523` n `51` status `ready` deltaP `3.6585` edge `81.7883` maxDD `0.0`
- `market_context_high->unknown_1h` score `236.0391` n `51` status `ready` deltaP `3.4137` edge `19.6558` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `66.9907` n `51` status `ready` deltaP `68.2292` edge `5.1277` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `58.8115` n `51` status `ready` deltaP `65.7986` edge `4.4623` maxDD `0.0`
- `market_context_high->equity_24h` score `27.7044` n `51` status `ready` deltaP `37.5` edge `2.0587` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `24.6475` n `51` status `ready` deltaP `50.8668` edge `1.7735` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `19.6217` n `51` status `ready` deltaP `46.7301` edge `1.3814` maxDD `-3.2901`
- `market_context_high->equity_4h` score `7.7633` n `51` status `ready` deltaP `33.9461` edge `0.4485` maxDD `-1.229`
- `market_context_high->commodity_24h` score `6.1996` n `51` status `ready` deltaP `41.5748` edge `0.61` maxDD `-3.3879`
- `market_context_high->index_24h` score `5.9229` n `51` status `ready` deltaP `38.0208` edge `0.2401` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `1.9644` n `51` status `ready` deltaP `10.7403` edge `0.3006` maxDD `-6.9613`
- `market_context_high->index_4h` score `1.8474` n `51` status `ready` deltaP `18.5438` edge `0.058` maxDD `-0.214`
- `market_context_high->crypto_alt_1h` score `1.4948` n `51` status `ready` deltaP `7.4322` edge `0.2386` maxDD `-5.387`
- `news_risk_high->crypto_major_1h` score `1.1934` n `35` status `ready` deltaP `4.4097` edge `0.1918` maxDD `-7.7401`
- `news_risk_high->metal_1h` score `0.6418` n `35` status `ready` deltaP `11.5098` edge `0.0032` maxDD `-0.116`
- `market_context_high->commodity_4h` score `0.6174` n `51` status `ready` deltaP `7.4247` edge `0.0782` maxDD `-1.0997`
- `market_context_high->fx_1h` score `0.3012` n `51` status `ready` deltaP `7.8813` edge `0.0009` maxDD `-0.2674`
- `news_risk_high->commodity_1h` score `-0.2041` n `35` status `ready` deltaP `-0.9923` edge `0.0032` maxDD `-0.1532`
- `news_risk_high->fx_1h` score `-0.261` n `35` status `ready` deltaP `-2.2028` edge `0.0069` maxDD `-0.0539`
- `market_context_high->fx_4h` score `-0.2876` n `51` status `ready` deltaP `8.5814` edge `-0.0108` maxDD `-1.2965`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

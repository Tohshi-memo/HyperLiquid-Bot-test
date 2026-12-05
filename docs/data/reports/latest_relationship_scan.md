# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T03:52:33.041259+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `6578`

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

- `market_context_high->unknown_4h` score `458.9372` n `99` status `ready` deltaP `1.7908` edge `38.2395` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `15.302` n `99` status `ready` deltaP `24.9527` edge `2.4305` maxDD `-38.4712`
- `market_context_high->equity_24h` score `11.5989` n `99` status `ready` deltaP `21.8277` edge `0.8407` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `6.7561` n `99` status `ready` deltaP `25.1833` edge `1.0035` maxDD `-15.751`
- `market_context_high->commodity_24h` score `6.1688` n `99` status `ready` deltaP `41.1774` edge `0.3319` maxDD `-3.3879`
- `market_context_high->index_24h` score `3.4404` n `99` status `ready` deltaP `25.6944` edge `0.1154` maxDD `0.0`
- `market_context_high->crypto_alt_4h` score `1.8708` n `99` status `ready` deltaP `12.3769` edge `0.6726` maxDD `-29.8876`
- `market_context_high->crypto_alt_24h` score `0.9035` n `99` status `ready` deltaP `20.2178` edge `1.3357` maxDD `-94.7057`
- `market_context_high->fx_1h` score `0.5528` n `99` status `ready` deltaP `10.9811` edge `0.0012` maxDD `-0.2674`
- `market_context_high->equity_4h` score `0.0857` n `99` status `ready` deltaP `4.1082` edge `0.1615` maxDD `-4.8992`
- `market_context_high->crypto_major_1h` score `0.0475` n `99` status `ready` deltaP `3.2011` edge `0.1641` maxDD `-11.6812`
- `market_context_high->commodity_1h` score `-0.2552` n `99` status `ready` deltaP `3.3494` edge `0.0011` maxDD `-1.1581`
- `market_context_high->fx_24h` score `-0.3702` n `99` status `ready` deltaP `13.7469` edge `0.0406` maxDD `-5.0429`
- `market_context_high->fx_4h` score `-0.4798` n `99` status `ready` deltaP `4.8303` edge `-0.0014` maxDD `-1.3298`
- `market_context_high->index_1h` score `-0.6018` n `99` status `ready` deltaP `-4.5092` edge `-0.0002` maxDD `-0.4176`
- `market_context_high->commodity_4h` score `-0.771` n `99` status `ready` deltaP `-1.0409` edge `0.0481` maxDD `-1.0997`
- `market_context_high->crypto_alt_1h` score `-0.9488` n `99` status `ready` deltaP `-0.989` edge `0.0992` maxDD `-13.4736`
- `market_context_high->equity_1h` score `-1.0103` n `99` status `ready` deltaP `-3.7243` edge `-0.0119` maxDD `-3.7569`
- `market_context_high->metal_1h` score `-1.1185` n `99` status `ready` deltaP `-9.8213` edge `-0.0154` maxDD `-1.0013`
- `market_context_high->index_4h` score `-1.1614` n `99` status `ready` deltaP `-7.2124` edge `0.0234` maxDD `-0.6043`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T23:22:26.457815+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `88`

- Symbol pattern count: `8604`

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

- `market_context_high->commodity_24h` score `2.6496` n `67` status `ready` deltaP `31.7371` edge `0.0478` maxDD `-2.4199`
- `market_context_high->equity_24h` score `2.1081` n `67` status `ready` deltaP `15.7702` edge `0.0902` maxDD `-0.2397`
- `market_context_high->fx_24h` score `0.6904` n `67` status `ready` deltaP `15.638` edge `0.0109` maxDD `-0.4649`
- `market_context_high->index_24h` score `0.4737` n `67` status `ready` deltaP `13.166` edge `0.0044` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.339` n `82` status `ready` deltaP `9.7342` edge `0.0007` maxDD `-0.1042`
- `market_context_high->fx_4h` score `0.0275` n `82` status `ready` deltaP `5.4878` edge `0.0053` maxDD `-0.1673`
- `market_context_high->metal_1h` score `-0.3519` n `82` status `ready` deltaP `1.3692` edge `0.0016` maxDD `-0.4674`
- `market_context_high->commodity_1h` score `-0.3769` n `82` status `ready` deltaP `-1.1976` edge `0.0059` maxDD `-0.366`
- `market_context_high->index_1h` score `-0.6559` n `82` status `ready` deltaP `-4.1076` edge `-0.0055` maxDD `-0.4295`
- `market_context_high->metal_24h` score `-0.8095` n `67` status `ready` deltaP `4.7341` edge `-0.0306` maxDD `-1.3792`
- `market_context_high->metal_4h` score `-0.9682` n `82` status `ready` deltaP `-0.6098` edge `-0.003` maxDD `-0.5561`
- `market_context_high->equity_1h` score `-1.2075` n `82` status `ready` deltaP `-3.8922` edge `-0.0358` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-2.1925` n `82` status `ready` deltaP `-24.0854` edge `0.014` maxDD `-1.0946`
- `market_context_high->index_4h` score `-2.3351` n `82` status `ready` deltaP `-16.6158` edge `-0.0138` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.8375` n `82` status `ready` deltaP `-11.2805` edge `-0.0849` maxDD `-6.9605`
- `market_context_high->crypto_major_1h` score `-3.866` n `82` status `ready` deltaP `-9.6064` edge `-0.0593` maxDD `-13.2394`
- `market_context_high->crypto_major_4h` score `-4.4994` n `82` status `ready` deltaP `-5.9451` edge `-0.0601` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.9432` n `82` status `ready` deltaP `-14.4005` edge `-0.1429` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-16.3396` n `82` status `ready` deltaP `-23.4756` edge `-0.4058` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-19.2982` n `67` status `ready` deltaP `-27.8192` edge `-0.4054` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

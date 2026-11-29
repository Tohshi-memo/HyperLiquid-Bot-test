# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T13:37:24.837139+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `88`

- Symbol pattern count: `9051`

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

- `market_context_high->equity_24h` score `1.1567` n `63` status `ready` deltaP `14.633` edge `0.0185` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `0.3651` n `63` status `ready` deltaP `28.6458` edge `0.0115` maxDD `-10.1198`
- `market_context_high->fx_24h` score `0.3575` n `63` status `ready` deltaP `11.9544` edge `0.0065` maxDD `-0.8958`
- `market_context_high->index_24h` score `0.3054` n `63` status `ready` deltaP `12.2024` edge `-0.0032` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.2548` n `87` status `ready` deltaP `8.0701` edge `0.001` maxDD `-0.1042`
- `market_context_high->fx_4h` score `-0.0623` n `82` status `ready` deltaP `3.8109` edge `0.0062` maxDD `-0.1673`
- `market_context_high->commodity_1h` score `-0.3388` n `87` status `ready` deltaP `-0.5747` edge `0.0075` maxDD `-0.4347`
- `market_context_high->metal_1h` score `-0.3738` n `87` status `ready` deltaP `1.3232` edge `-0.0009` maxDD `-0.4674`
- `market_context_high->metal_4h` score `-0.4829` n `82` status `ready` deltaP `1.0671` edge `0.0046` maxDD `-0.5561`
- `market_context_high->index_1h` score `-0.6368` n `87` status `ready` deltaP `-3.7718` edge `-0.0053` maxDD `-0.4295`
- `market_context_high->metal_24h` score `-1.0113` n `63` status `ready` deltaP `1.5129` edge `-0.035` maxDD `-1.3792`
- `market_context_high->equity_1h` score `-1.0464` n `87` status `ready` deltaP `-1.0186` edge `-0.0343` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-2.2508` n `87` status `ready` deltaP `-6.6212` edge `-0.0456` maxDD `-13.2394`
- `market_context_high->index_4h` score `-2.3079` n `82` status `ready` deltaP `-15.8536` edge `-0.0154` maxDD `-0.984`
- `market_context_high->commodity_4h` score `-2.3116` n `82` status `ready` deltaP `-21.1891` edge `0.0027` maxDD `-2.9572`
- `market_context_high->equity_4h` score `-4.7789` n `82` status `ready` deltaP `-11.8902` edge `-0.1153` maxDD `-6.9605`
- `market_context_high->crypto_alt_1h` score `-5.4408` n `87` status `ready` deltaP `-10.1762` edge `-0.1292` maxDD `-16.8423`
- `market_context_high->crypto_major_4h` score `-7.8996` n `82` status `ready` deltaP `-4.5731` edge `-0.1507` maxDD `-24.836`
- `market_context_high->crypto_alt_4h` score `-17.248` n `82` status `ready` deltaP `-22.561` edge `-0.4876` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-22.9695` n `63` status `ready` deltaP `-33.631` edge `-0.6726` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

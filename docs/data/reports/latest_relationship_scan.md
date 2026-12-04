# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-04T23:37:28.620996+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `6078`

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

- `market_context_high->unknown_4h` score `293.9979` n `116` status `ready` deltaP `1.9344` edge `24.4936` maxDD `-0.2004`
- `market_context_high->equity_24h` score `6.4455` n `116` status `ready` deltaP `13.9608` edge `0.4637` maxDD `-0.2384`
- `market_context_high->crypto_major_24h` score `6.3152` n `116` status `ready` deltaP `15.7747` edge `1.7218` maxDD `-63.3858`
- `market_context_high->commodity_24h` score `5.3908` n `116` status `ready` deltaP `40.0024` edge `0.2749` maxDD `-3.3879`
- `market_context_high->crypto_major_4h` score `2.8398` n `116` status `ready` deltaP `18.4346` edge `0.7183` maxDD `-24.836`
- `market_context_high->index_24h` score `1.3758` n `116` status `ready` deltaP `14.4816` edge `0.0708` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.4293` n `116` status `ready` deltaP `12.1774` edge `0.0022` maxDD `-0.2674`
- `market_context_high->crypto_major_1h` score `-0.1428` n `116` status `ready` deltaP `3.2882` edge `0.1586` maxDD `-13.2394`
- `market_context_high->fx_24h` score `-0.1673` n `116` status `ready` deltaP `16.7924` edge `0.0463` maxDD `-5.0429`
- `market_context_high->fx_4h` score `-0.1705` n `116` status `ready` deltaP `7.1594` edge `0.0014` maxDD `-1.3462`
- `market_context_high->commodity_1h` score `-0.2698` n `116` status `ready` deltaP `3.1437` edge `0.0006` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.5621` n `116` status `ready` deltaP `-3.1437` edge `0.0001` maxDD `-0.4295`
- `market_context_high->commodity_4h` score `-0.8065` n `116` status `ready` deltaP `-1.3983` edge `0.0405` maxDD `-1.0997`
- `market_context_high->equity_4h` score `-0.8264` n `116` status `ready` deltaP `0.2418` edge `0.0956` maxDD `-6.9193`
- `market_context_high->equity_1h` score `-0.8629` n `116` status `ready` deltaP `-1.9409` edge `-0.0049` maxDD `-3.7569`
- `market_context_high->metal_1h` score `-0.9289` n `116` status `ready` deltaP `-6.5197` edge `-0.0129` maxDD `-1.0176`
- `market_context_high->crypto_alt_1h` score `-1.4625` n `116` status `ready` deltaP `-2.4469` edge `0.0843` maxDD `-16.7721`
- `market_context_high->index_4h` score `-1.7541` n `116` status `ready` deltaP `-9.5984` edge `0.0139` maxDD `-0.984`
- `market_context_high->metal_4h` score `-2.7738` n `116` status `ready` deltaP `-15.0231` edge `-0.0378` maxDD `-2.1226`
- `market_context_high->crypto_alt_4h` score `-3.4657` n `116` status `ready` deltaP `5.1409` edge `0.318` maxDD `-52.3937`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

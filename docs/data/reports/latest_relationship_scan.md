# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T21:07:30.598807+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8504`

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

- `market_context_high->unknown_4h` score `16.7752` n `92` status `ready` deltaP `1.4846` edge `1.3947` maxDD `-0.2001`
- `market_context_high->equity_24h` score `2.834` n `80` status `ready` deltaP `13.8194` edge `0.1637` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `2.8144` n `80` status `ready` deltaP `30.0347` edge `0.0343` maxDD `0.0`
- `market_context_high->index_24h` score `0.7113` n `80` status `ready` deltaP `11.2153` edge `0.0372` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.3431` n `103` status `ready` deltaP `7.9574` edge `-0.0004` maxDD `-0.2578`
- `market_context_high->fx_24h` score `-0.122` n `80` status `ready` deltaP `9.4444` edge `0.01` maxDD `-1.7545`
- `market_context_high->commodity_1h` score `-0.6336` n `103` status `ready` deltaP `-3.2527` edge `-0.0034` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6681` n `103` status `ready` deltaP `-4.6727` edge `-0.0033` maxDD `-0.4295`
- `market_context_high->metal_4h` score `-0.6709` n `92` status `ready` deltaP `-2.5185` edge `0.0044` maxDD `-0.5561`
- `market_context_high->metal_1h` score `-0.7704` n `103` status `ready` deltaP `-4.8907` edge `-0.0057` maxDD `-0.837`
- `market_context_high->fx_4h` score `-0.9623` n `92` status `ready` deltaP `-0.6893` edge `-0.0088` maxDD `-1.3434`
- `market_context_high->equity_4h` score `-1.3889` n `92` status `ready` deltaP `-4.6329` edge `0.0565` maxDD `-6.9605`
- `market_context_high->metal_24h` score `-1.4097` n `80` status `ready` deltaP `1.6667` edge `-0.0871` maxDD `-1.3792`
- `market_context_high->commodity_4h` score `-1.5076` n `92` status `ready` deltaP `-14.4552` edge `0.0376` maxDD `-1.0946`
- `market_context_high->index_4h` score `-1.85` n `92` status `ready` deltaP `-10.3327` edge `0.0065` maxDD `-0.984`
- `market_context_high->equity_1h` score `-1.9528` n `103` status `ready` deltaP `-5.2758` edge `-0.0345` maxDD `-3.7783`
- `market_context_high->crypto_major_4h` score `-2.6229` n `92` status `ready` deltaP `3.7115` edge `0.1161` maxDD `-24.836`
- `market_context_high->crypto_major_1h` score `-3.6921` n `103` status `ready` deltaP `-10.793` edge `-0.0369` maxDD `-13.2394`
- `market_context_high->crypto_alt_1h` score `-5.462` n `103` status `ready` deltaP `-14.2957` edge `-0.1035` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-9.1348` n `92` status `ready` deltaP `-13.9051` edge `-0.2791` maxDD `-52.6129`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

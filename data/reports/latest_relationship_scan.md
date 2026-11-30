# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T22:26:12.646670+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8408`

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

- `market_context_high->unknown_4h` score `34.7316` n `96` status `ready` deltaP `1.2704` edge `2.8925` maxDD `-0.2001`
- `market_context_high->commodity_24h` score `2.9894` n `80` status `ready` deltaP `30.9028` edge `0.0431` maxDD `0.0`
- `market_context_high->equity_24h` score `2.0686` n `80` status `ready` deltaP `12.9514` edge `0.1057` maxDD `-0.2397`
- `market_context_high->index_24h` score `0.5866` n `80` status `ready` deltaP `10.3472` edge `0.0326` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.3185` n `108` status `ready` deltaP `8.2779` edge `-0.0003` maxDD `-0.2674`
- `market_context_high->fx_24h` score `-0.0425` n `80` status `ready` deltaP `10.3125` edge `0.0144` maxDD `-1.7545`
- `market_context_high->index_1h` score `-0.7096` n `108` status `ready` deltaP `-5.3504` edge `-0.0041` maxDD `-0.4295`
- `market_context_high->metal_4h` score `-0.7669` n `96` status `ready` deltaP `-3.811` edge `0.0025` maxDD `-0.6997`
- `market_context_high->commodity_1h` score `-0.8594` n `108` status `ready` deltaP `-1.7964` edge `-0.0035` maxDD `-1.1581`
- `market_context_high->fx_4h` score `-0.9448` n `96` status `ready` deltaP `-0.0508` edge `-0.0074` maxDD `-1.3462`
- `market_context_high->equity_1h` score `-1.1492` n `108` status `ready` deltaP `-3.7148` edge `-0.0295` maxDD `-3.7783`
- `market_context_high->metal_1h` score `-1.3418` n `108` status `ready` deltaP `-6.3595` edge `-0.0067` maxDD `-1.0176`
- `market_context_high->equity_4h` score `-1.3784` n `96` status `ready` deltaP `-4.1921` edge `0.0549` maxDD `-6.9605`
- `market_context_high->metal_24h` score `-1.4565` n `80` status `ready` deltaP `1.6667` edge `-0.0931` maxDD `-1.3792`
- `market_context_high->commodity_4h` score `-1.6484` n `96` status `ready` deltaP `-15.7521` edge `0.0282` maxDD `-1.0946`
- `market_context_high->index_4h` score `-1.9116` n `96` status `ready` deltaP `-11.3821` edge `0.0056` maxDD `-0.984`
- `market_context_high->crypto_major_1h` score `-2.0833` n `108` status `ready` deltaP `-8.605` edge `-0.0109` maxDD `-13.2394`
- `market_context_high->crypto_major_4h` score `-2.4119` n `96` status `ready` deltaP `4.9796` edge `0.1347` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-3.2579` n `108` status `ready` deltaP `-11.9428` edge `-0.0817` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-8.6885` n `96` status `ready` deltaP `-11.0518` edge `-0.2409` maxDD `-52.6129`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

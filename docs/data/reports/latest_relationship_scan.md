# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T13:52:34.329484+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8316`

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

- `market_context_high->equity_24h` score `6.7125` n `80` status `ready` deltaP `18.6806` edge `0.4545` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `2.2202` n `80` status `ready` deltaP `27.2569` edge `0.0033` maxDD `0.0`
- `market_context_high->index_24h` score `1.4001` n `80` status `ready` deltaP `16.0764` edge `0.0622` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.2426` n `92` status `ready` deltaP `8.3181` edge `-0.0003` maxDD `-0.2578`
- `market_context_high->commodity_1h` score `-0.4478` n `92` status `ready` deltaP `-2.5449` edge `0.0058` maxDD `-0.366`
- `market_context_high->metal_1h` score `-0.5239` n `92` status `ready` deltaP `-0.6769` edge `-0.0044` maxDD `-0.6603`
- `market_context_high->fx_24h` score `-0.571` n `80` status `ready` deltaP `4.4097` edge `-0.014` maxDD `-1.7545`
- `market_context_high->index_1h` score `-0.6082` n `92` status `ready` deltaP `-3.5212` edge `-0.0033` maxDD `-0.4295`
- `market_context_high->metal_4h` score `-0.6566` n `92` status `ready` deltaP `-2.2137` edge `0.0042` maxDD `-0.5561`
- `market_context_high->equity_4h` score `-1.0135` n `92` status `ready` deltaP `-2.4987` edge `0.0904` maxDD `-6.9605`
- `market_context_high->fx_4h` score `-1.0266` n `92` status `ready` deltaP `-1.299` edge `-0.0101` maxDD `-1.3434`
- `market_context_high->metal_24h` score `-1.1414` n `80` status `ready` deltaP `1.6667` edge `-0.0527` maxDD `-1.3792`
- `market_context_high->commodity_4h` score `-1.6137` n `92` status `ready` deltaP `-15.3698` edge `0.0301` maxDD `-1.0946`
- `market_context_high->equity_1h` score `-1.7377` n `92` status `ready` deltaP `-3.7425` edge `-0.0268` maxDD `-3.7783`
- `market_context_high->index_4h` score `-1.7686` n `92` status `ready` deltaP `-8.9607` edge `0.0078` maxDD `-0.984`
- `market_context_high->crypto_major_1h` score `-2.1255` n `92` status `ready` deltaP `-8.2466` edge `-0.0187` maxDD `-13.2394`
- `market_context_high->crypto_major_4h` score `-2.2333` n `92` status `ready` deltaP `4.1689` edge `0.163` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.3767` n `92` status `ready` deltaP `-13.1997` edge `-0.1037` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-8.6579` n `92` status `ready` deltaP `-12.5332` edge `-0.2271` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-9.6197` n `80` status `ready` deltaP `-19.9306` edge `-0.0831` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

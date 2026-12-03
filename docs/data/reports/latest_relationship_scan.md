# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-03T01:07:31.940891+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8114`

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

- `market_context_high->unknown_4h` score `309.0492` n `116` status `ready` deltaP `0.7149` edge `25.756` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.6261` n `116` status `ready` deltaP `30.4538` edge `0.1915` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.3834` n `116` status `ready` deltaP `11.2792` edge `0.0023` maxDD `-0.2674`
- `market_context_high->crypto_major_4h` score `0.0639` n `116` status `ready` deltaP `12.9468` edge `0.399` maxDD `-24.836`
- `market_context_high->equity_24h` score `0.0434` n `116` status `ready` deltaP `8.2316` edge `-0.0316` maxDD `-0.2397`
- `market_context_high->fx_4h` score `-0.0476` n `116` status `ready` deltaP `9.5984` edge `0.0009` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.1734` n `116` status `ready` deltaP `18.3549` edge `0.0351` maxDD `-5.0429`
- `market_context_high->index_24h` score `-0.2834` n `116` status `ready` deltaP `3.7177` edge `0.0043` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.6147` n `116` status `ready` deltaP `-2.6946` edge `-0.0047` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6618` n `116` status `ready` deltaP `-4.491` edge `-0.0037` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.9787` n `116` status `ready` deltaP `-7.1185` edge `-0.0153` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-1.2115` n `116` status `ready` deltaP `-3.4741` edge `-0.0391` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-1.3659` n `116` status `ready` deltaP `-3.598` edge `0.0477` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.4493` n `116` status `ready` deltaP `-10.8495` edge `0.0211` maxDD `-1.0997`
- `market_context_high->equity_4h` score `-1.8491` n `116` status `ready` deltaP `-2.6545` edge `-0.0157` maxDD `-6.9605`
- `market_context_high->index_4h` score `-1.9792` n `116` status `ready` deltaP `-12.0374` edge `0.0013` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.5843` n `116` status `ready` deltaP `-8.4349` edge `-0.0196` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.7207` n `116` status `ready` deltaP `-13.8036` edge `-0.0415` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.8971` n `116` status `ready` deltaP `-1.4667` edge `-0.2151` maxDD `-7.6573`
- `market_context_high->crypto_major_24h` score `-5.1065` n `116` status `ready` deltaP `2.4066` edge `0.3466` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

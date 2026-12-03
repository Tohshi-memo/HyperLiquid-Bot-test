# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-03T06:07:36.404736+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8656`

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

- `market_context_high->unknown_4h` score `256.381` n `116` status `ready` deltaP `0.5625` edge `21.368` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.9779` n `116` status `ready` deltaP `33.2316` edge `0.2023` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.4262` n `116` status `ready` deltaP `12.0277` edge `0.0028` maxDD `-0.2674`
- `market_context_high->crypto_major_4h` score `0.1605` n `116` status `ready` deltaP `12.7944` edge `0.4124` maxDD `-24.836`
- `market_context_high->fx_4h` score `0.0859` n `116` status `ready` deltaP `11.5801` edge `0.0048` maxDD `-1.3462`
- `market_context_high->fx_24h` score `0.0429` n `116` status `ready` deltaP `21.4799` edge `0.042` maxDD `-5.0429`
- `market_context_high->equity_24h` score `0.017` n `116` status `ready` deltaP `8.2316` edge `-0.0338` maxDD `-0.2397`
- `market_context_high->index_24h` score `-0.2587` n `116` status `ready` deltaP `3.8913` edge `0.0052` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.5649` n `116` status `ready` deltaP `-1.7964` edge `-0.0043` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.703` n `116` status `ready` deltaP `-5.0898` edge `-0.005` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.9889` n `116` status `ready` deltaP `-7.1185` edge `-0.0166` maxDD `-1.0176`
- `market_context_high->crypto_major_1h` score `-1.2302` n `116` status `ready` deltaP `-3.1489` edge `0.0621` maxDD `-13.2394`
- `market_context_high->equity_1h` score `-1.3386` n `116` status `ready` deltaP `-4.3723` edge `-0.0494` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-1.4214` n `116` status `ready` deltaP `-10.0873` edge `0.0196` maxDD `-1.0997`
- `market_context_high->index_4h` score `-2.1529` n `116` status `ready` deltaP `-14.4764` edge `-0.0047` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.3473` n `116` status `ready` deltaP `-5.0935` edge `-0.0633` maxDD `-6.9605`
- `market_context_high->crypto_alt_1h` score `-2.5452` n `116` status `ready` deltaP `-8.884` edge `-0.0116` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.981` n `116` status `ready` deltaP `-15.6329` edge `-0.051` maxDD `-2.1226`
- `market_context_high->crypto_major_24h` score `-3.9884` n `116` status `ready` deltaP `5.8789` edge `0.4668` maxDD `-63.3858`
- `market_context_high->metal_24h` score `-5.1095` n `116` status `ready` deltaP `-1.4667` edge `-0.2328` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

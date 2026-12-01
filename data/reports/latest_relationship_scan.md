# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-01T19:07:30.716344+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7776`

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

- `market_context_high->unknown_4h` score `153.5204` n `116` status `ready` deltaP `0.41` edge `12.7973` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `2.4577` n `99` status `ready` deltaP `27.983` edge `0.1106` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.3943` n `116` status `ready` deltaP `11.5786` edge `0.0017` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.1426` n `116` status `ready` deltaP `7.9216` edge `-0.0001` maxDD `-1.3462`
- `market_context_high->commodity_1h` score `-0.5867` n `116` status `ready` deltaP `-1.9461` edge `-0.0061` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6338` n `116` status `ready` deltaP `-3.8922` edge `-0.0041` maxDD `-0.4295`
- `market_context_high->fx_24h` score `-0.7385` n `99` status `ready` deltaP `10.9532` edge `0.012` maxDD `-5.0429`
- `market_context_high->metal_1h` score `-0.9055` n `116` status `ready` deltaP `-6.0706` edge `-0.0129` maxDD `-1.0176`
- `market_context_high->crypto_major_4h` score `-0.9452` n `116` status `ready` deltaP `9.4407` edge `0.293` maxDD `-24.836`
- `market_context_high->index_24h` score `-1.1807` n `99` status `ready` deltaP `-1.1837` edge `-0.0378` maxDD `-0.2158`
- `market_context_high->equity_1h` score `-1.2693` n `116` status `ready` deltaP `-3.1747` edge `-0.0485` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-1.541` n `116` status `ready` deltaP `-11.3068` edge `0.0124` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.666` n `116` status `ready` deltaP `-5.3944` edge `0.0212` maxDD `-13.2394`
- `market_context_high->index_4h` score `-1.8926` n `116` status `ready` deltaP `-10.0557` edge `-0.0008` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.1566` n `116` status `ready` deltaP `-2.807` edge `-0.0541` maxDD `-6.9605`
- `market_context_high->metal_4h` score `-2.3696` n `116` status `ready` deltaP `-10.45` edge `-0.0346` maxDD `-2.1226`
- `market_context_high->crypto_alt_1h` score `-2.8829` n `116` status `ready` deltaP `-9.6325` edge `-0.0499` maxDD `-16.7721`
- `market_context_high->metal_24h` score `-4.3433` n `99` status `ready` deltaP `-13.0524` edge `-0.2866` maxDD `-7.6573`
- `market_context_high->crypto_alt_4h` score `-7.0108` n `116` status `ready` deltaP `-5.2249` edge `-0.0674` maxDD `-52.3937`
- `market_context_high->equity_24h` score `-7.3823` n `99` status `ready` deltaP `1.4205` edge `-0.605` maxDD `-0.2397`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

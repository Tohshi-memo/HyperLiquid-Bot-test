# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-03T01:52:28.276329+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8193`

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

- `market_context_high->unknown_4h` score `318.2434` n `116` status `ready` deltaP `0.5625` edge `26.5232` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.6321` n `116` status `ready` deltaP `30.4538` edge `0.192` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.3834` n `116` status `ready` deltaP `11.2792` edge `0.0023` maxDD `-0.2674`
- `market_context_high->crypto_major_4h` score `0.1259` n `116` status `ready` deltaP `13.4041` edge `0.4039` maxDD `-24.836`
- `market_context_high->equity_24h` score `0.0338` n `116` status `ready` deltaP `8.2316` edge `-0.0324` maxDD `-0.2397`
- `market_context_high->fx_4h` score `-0.0461` n `116` status `ready` deltaP `9.5984` edge `0.0011` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.1597` n `116` status `ready` deltaP `18.5285` edge `0.0357` maxDD `-5.0429`
- `market_context_high->index_24h` score `-0.2659` n `116` status `ready` deltaP `3.8913` edge `0.0046` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.6077` n `116` status `ready` deltaP `-2.5449` edge `-0.0048` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6805` n `116` status `ready` deltaP `-4.7904` edge `-0.0041` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.974` n `116` status `ready` deltaP `-7.1185` edge `-0.0147` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-1.2505` n `116` status `ready` deltaP `-3.7735` edge `-0.0421` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-1.3596` n `116` status `ready` deltaP `-3.598` edge `0.0485` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.4216` n `116` status `ready` deltaP `-10.3922` edge `0.0216` maxDD `-1.0997`
- `market_context_high->equity_4h` score `-1.8688` n `116` status `ready` deltaP `-2.807` edge `-0.0172` maxDD `-6.9605`
- `market_context_high->index_4h` score `-1.9887` n `116` status `ready` deltaP `-12.1899` edge `0.0011` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.5796` n `116` status `ready` deltaP `-8.4349` edge `-0.019` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.6735` n `116` status `ready` deltaP `-13.4987` edge `-0.0396` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.9487` n `116` status `ready` deltaP `-1.4667` edge `-0.2194` maxDD `-7.6573`
- `market_context_high->crypto_major_24h` score `-5.0162` n `116` status `ready` deltaP `2.9275` edge `0.3547` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

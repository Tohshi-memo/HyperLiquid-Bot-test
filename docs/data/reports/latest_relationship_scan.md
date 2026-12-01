# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-01T15:22:40.055718+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8072`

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

- `market_context_high->unknown_4h` score `69.206` n `116` status `ready` deltaP `0.41` edge `5.7711` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `1.7035` n `92` status `ready` deltaP `27.0607` edge `0.0539` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.4192` n `116` status `ready` deltaP `12.0277` edge `0.0019` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.1268` n `116` status `ready` deltaP `8.2264` edge `-0.0001` maxDD `-1.3462`
- `market_context_high->index_1h` score `-0.626` n `116` status `ready` deltaP `-3.7425` edge `-0.0041` maxDD `-0.4295`
- `market_context_high->commodity_1h` score `-0.6303` n `116` status `ready` deltaP `-2.3952` edge `-0.0087` maxDD `-1.1581`
- `market_context_high->fx_24h` score `-0.8877` n `92` status `ready` deltaP `9.1939` edge `0.0046` maxDD `-5.0429`
- `market_context_high->metal_1h` score `-0.9032` n `116` status `ready` deltaP `-6.0706` edge `-0.0126` maxDD `-1.0176`
- `market_context_high->index_24h` score `-0.9189` n `92` status `ready` deltaP `0.4982` edge `-0.0272` maxDD `-0.2158`
- `market_context_high->crypto_major_4h` score `-1.0541` n `116` status `ready` deltaP `8.8309` edge `0.2831` maxDD `-24.836`
- `market_context_high->equity_1h` score `-1.2131` n `116` status `ready` deltaP `-2.8753` edge `-0.0433` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-1.4659` n `116` status `ready` deltaP `-11.1544` edge `0.021` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.6769` n `116` status `ready` deltaP `-5.5441` edge `0.0208` maxDD `-13.2394`
- `market_context_high->index_4h` score `-1.849` n `116` status `ready` deltaP `-9.2935` edge `-0.0003` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.0088` n `116` status `ready` deltaP `-2.3496` edge `-0.0382` maxDD `-6.9605`
- `market_context_high->metal_4h` score `-2.5062` n `116` status `ready` deltaP `-11.2122` edge `-0.0409` maxDD `-2.1226`
- `market_context_high->crypto_alt_1h` score `-2.8299` n `116` status `ready` deltaP `-8.884` edge `-0.0481` maxDD `-16.7721`
- `market_context_high->metal_24h` score `-4.0975` n `92` status `ready` deltaP `-10.7941` edge `-0.2719` maxDD `-7.5166`
- `market_context_high->equity_24h` score `-6.655` n `92` status `ready` deltaP `3.1023` edge `-0.5556` maxDD `-0.2397`
- `market_context_high->crypto_alt_4h` score `-6.8915` n `116` status `ready` deltaP `-4.3103` edge `-0.0582` maxDD `-52.3937`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

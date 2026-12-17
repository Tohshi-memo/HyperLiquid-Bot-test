# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T20:37:56.612876+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9121`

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

- `market_context_high->unknown_24h` score `952.7922` n `33` status `ready` deltaP `3.4722` edge `79.3762` maxDD `0.0`
- `news_risk_high->unknown_4h` score `876.8034` n `39` status `ready` deltaP `5.8748` edge `73.035` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `650.3103` n `39` status `ready` deltaP `-4.2201` edge `54.2304` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `224.0463` n `38` status `ready` deltaP `-2.2224` edge `18.7348` maxDD `-1.9569`
- `market_context_high->unknown_1h` score `193.3641` n `38` status `ready` deltaP `5.468` edge `16.0964` maxDD `-0.5344`
- `market_context_high->crypto_alt_24h` score `12.1061` n `33` status `ready` deltaP `22.2065` edge `0.9268` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `8.7545` n `33` status `ready` deltaP `20.2967` edge `0.6725` maxDD `-4.5951`
- `market_context_high->equity_24h` score `4.2327` n `33` status `ready` deltaP `19.3971` edge `0.3086` maxDD `-5.1486`
- `market_context_high->commodity_24h` score `3.2362` n `33` status `ready` deltaP `34.3277` edge `0.2211` maxDD `-2.1381`
- `market_context_high->metal_24h` score `3.1746` n `33` status `ready` deltaP `23.6585` edge `0.1486` maxDD `-1.6753`
- `market_context_high->index_24h` score `2.6682` n `33` status `ready` deltaP `28.6932` edge `0.0556` maxDD `-0.2963`
- `market_context_high->crypto_alt_1h` score `2.2385` n `38` status `ready` deltaP `25.4806` edge `0.0397` maxDD `-0.8425`
- `news_risk_high->commodity_24h` score `2.0091` n `39` status `ready` deltaP `26.4023` edge `0.1078` maxDD `-0.4321`
- `market_context_high->commodity_1h` score `1.2643` n `38` status `ready` deltaP `15.2537` edge `0.0261` maxDD `-0.4615`
- `news_risk_high->fx_4h` score `1.0487` n `39` status `ready` deltaP `17.4015` edge `0.006` maxDD `-0.1029`
- `market_context_high->commodity_4h` score `0.8389` n `38` status `ready` deltaP `10.9435` edge `0.0749` maxDD `-0.8915`
- `news_risk_high->metal_4h` score `0.7675` n `39` status `ready` deltaP `15.24` edge `-0.0035` maxDD `-0.0649`
- `news_risk_high->commodity_4h` score `0.3901` n `39` status `ready` deltaP `9.4591` edge `0.0201` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.1416` n `39` status `ready` deltaP `6.7289` edge `-0.001` maxDD `-0.056`
- `market_context_high->fx_4h` score `-0.0785` n `38` status `ready` deltaP `6.0654` edge `-0.0036` maxDD `-0.4183`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

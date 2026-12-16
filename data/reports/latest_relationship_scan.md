# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T08:07:34.634007+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8499`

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

- `news_risk_high->unknown_4h` score `766.4177` n `39` status `ready` deltaP `2.0638` edge `63.8616` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `740.8105` n `32` status `ready` deltaP `4.8611` edge `61.7018` maxDD `0.0`
- `market_context_high->unknown_4h` score `487.5101` n `32` status `ready` deltaP `9.7561` edge `40.5608` maxDD `0.0`
- `market_context_high->unknown_1h` score `217.9524` n `32` status `ready` deltaP `3.2186` edge `18.1483` maxDD `-0.231`
- `news_risk_high->unknown_24h` score `53.7351` n `39` status `ready` deltaP `-2.8312` edge `4.5065` maxDD `-0.1095`
- `market_context_high->crypto_alt_24h` score `10.7148` n `32` status `ready` deltaP `32.6389` edge `1.2221` maxDD `-2.2802`
- `market_context_high->equity_24h` score `9.1834` n `32` status `ready` deltaP `37.6736` edge `1.012` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `8.5854` n `32` status `ready` deltaP `26.2153` edge `1.0042` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `4.9356` n `39` status `ready` deltaP `43.5898` edge `0.3684` maxDD `-0.4321`
- `market_context_high->index_24h` score `2.9528` n `32` status `ready` deltaP `41.1458` edge `0.1288` maxDD `-0.2963`
- `market_context_high->commodity_24h` score `2.4976` n `32` status `ready` deltaP `32.2917` edge `0.1994` maxDD `-4.8916`
- `market_context_high->metal_24h` score `1.889` n `32` status `ready` deltaP `15.7986` edge `0.1828` maxDD `-1.6753`
- `market_context_high->fx_4h` score `1.7763` n `32` status `ready` deltaP `23.628` edge `0.0118` maxDD `-0.0372`
- `news_risk_high->metal_4h` score `1.6605` n `39` status `ready` deltaP `21.0327` edge `0.0323` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `1.278` n `32` status `ready` deltaP `23.5404` edge `0.0475` maxDD `-1.9143`
- `market_context_high->metal_4h` score `1.22` n `32` status `ready` deltaP `17.9878` edge `0.0581` maxDD `-0.0615`
- `news_risk_high->fx_4h` score `1.0673` n `39` status `ready` deltaP `17.8588` edge `0.0045` maxDD `-0.1029`
- `news_risk_high->commodity_4h` score `0.8505` n `39` status `ready` deltaP `15.2518` edge `0.0405` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.4251` n `39` status `ready` deltaP `10.9205` edge `0.0074` maxDD `-0.056`
- `market_context_high->fx_24h` score `0.2225` n `32` status `ready` deltaP `7.6389` edge `0.0048` maxDD `-0.3081`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-08T01:37:28.932062+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `64`

- Symbol pattern count: `5464`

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

- `news_risk_high->crypto_major_24h` score `91.3251` n `53` status `ready` deltaP `60.276` edge `7.45` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `76.2127` n `53` status `ready` deltaP `58.2911` edge `6.0096` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `22.8253` n `53` status `ready` deltaP `47.3725` edge `1.6035` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `16.0485` n `53` status `ready` deltaP `35.7426` edge `1.1623` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `12.0042` n `53` status `ready` deltaP `33.2662` edge `0.8582` maxDD `-3.0365`
- `news_risk_high->index_24h` score `5.8969` n `53` status `ready` deltaP `49.8185` edge `0.1735` maxDD `-0.1373`
- `news_risk_high->commodity_24h` score `4.5176` n `53` status `ready` deltaP `29.4496` edge `0.2305` maxDD `-0.6961`
- `news_risk_high->commodity_4h` score `3.6736` n `53` status `ready` deltaP `41.3081` edge `0.055` maxDD `-0.2737`
- `news_risk_high->metal_24h` score `3.1075` n `53` status `ready` deltaP `35.8948` edge `0.0239` maxDD `-0.0059`
- `news_risk_high->fx_4h` score `3.0734` n `53` status `ready` deltaP `37.802` edge `0.0224` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.9993` n `53` status `ready` deltaP `12.4421` edge `0.2954` maxDD `-8.2723`
- `news_risk_high->crypto_alt_1h` score `1.5888` n `53` status `ready` deltaP `6.423` edge `0.1859` maxDD `-6.039`
- `news_risk_high->commodity_1h` score `1.1291` n `53` status `ready` deltaP `16.066` edge `0.0139` maxDD `-0.1532`
- `news_risk_high->metal_4h` score `1.127` n `53` status `ready` deltaP `18.8219` edge `0.0034` maxDD `-0.1305`
- `news_risk_high->equity_4h` score `0.9483` n `53` status `ready` deltaP `4.6595` edge `0.1067` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.2164` n `53` status `ready` deltaP `5.9739` edge `0.0051` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.3473` n `53` status `ready` deltaP `0.5254` edge `-0.0012` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.4451` n `53` status `ready` deltaP `-0.2542` edge `0.0223` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6298` n `53` status `ready` deltaP `-4.8667` edge `-0.002` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.0209` n `53` status `ready` deltaP `-1.6056` edge `0.019` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

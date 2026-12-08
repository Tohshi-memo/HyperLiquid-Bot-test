# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-08T19:22:45.099720+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `6105`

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

- `news_risk_high->crypto_major_24h` score `91.7679` n `53` status `ready` deltaP `59.3619` edge `7.493` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `72.7191` n `53` status `ready` deltaP `47.291` edge `5.7918` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `17.7734` n `53` status `ready` deltaP `41.3882` edge `1.2224` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.9533` n `53` status `ready` deltaP `34.5231` edge `1.1625` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.5903` n `53` status `ready` deltaP `31.437` edge `0.8359` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.5177` n `53` status `ready` deltaP `40.1467` edge `0.4092` maxDD `-0.6961`
- `news_risk_high->index_24h` score `5.8095` n `53` status `ready` deltaP `48.8764` edge `0.1725` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `3.9408` n `53` status `ready` deltaP `41.9179` edge `0.0732` maxDD `-0.2737`
- `news_risk_high->metal_24h` score `3.786` n `53` status `ready` deltaP `39.6063` edge `0.0557` maxDD `-0.0059`
- `news_risk_high->fx_4h` score `3.0078` n `53` status `ready` deltaP `37.1923` edge `0.021` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.9106` n `53` status `ready` deltaP `11.6936` edge `0.293` maxDD `-8.2723`
- `news_risk_high->equity_4h` score `1.5592` n `53` status `ready` deltaP `6.6412` edge `0.1444` maxDD `-1.3657`
- `news_risk_high->crypto_alt_1h` score `1.5229` n `53` status `ready` deltaP `5.8242` edge `0.1844` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.4743` n `53` status `ready` deltaP `22.0231` edge `0.011` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.2873` n `53` status `ready` deltaP `17.2636` edge `0.0191` maxDD `-0.1532`
- `news_risk_high->fx_1h` score `0.1529` n `53` status `ready` deltaP `5.2254` edge `0.0048` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.1808` n `53` status `ready` deltaP `2.1721` edge `0.0017` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.2831` n `53` status `ready` deltaP `0.1949` edge `0.0328` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6306` n `53` status `ready` deltaP `-4.8667` edge `-0.0021` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.2551` n `53` status `ready` deltaP `-4.6253` edge `0.0091` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-09T04:52:28.705083+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `6109`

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

- `news_risk_high->crypto_major_24h` score `94.2673` n `51` status `ready` deltaP `58.4253` edge `7.6577` maxDD `-13.6609`
- `news_risk_high->crypto_alt_24h` score `74.1538` n `51` status `ready` deltaP `46.0784` edge `5.9104` maxDD `-2.3821`
- `news_risk_high->equity_24h` score `17.002` n `51` status `ready` deltaP `39.9509` edge `1.1677` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.9005` n `51` status `ready` deltaP `34.7023` edge `1.1569` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.6851` n `51` status `ready` deltaP `31.9166` edge `0.8406` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.5625` n `51` status `ready` deltaP `41.0743` edge `0.4053` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.4961` n `51` status `ready` deltaP `46.3236` edge `0.1634` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `4.8431` n `51` status `ready` deltaP `46.1295` edge `0.1003` maxDD `-0.0059`
- `news_risk_high->commodity_4h` score `4.1663` n `51` status `ready` deltaP `44.5271` edge `0.0746` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.9902` n `51` status `ready` deltaP `11.9525` edge `0.2979` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.717` n `51` status `ready` deltaP `33.8564` edge `0.019` maxDD `-0.1304`
- `news_risk_high->crypto_alt_1h` score `1.5977` n `51` status `ready` deltaP `6.0849` edge `0.1889` maxDD `-6.039`
- `news_risk_high->equity_4h` score `1.3696` n `51` status `ready` deltaP `6.7313` edge `0.128` maxDD `-1.3657`
- `news_risk_high->metal_4h` score `1.364` n `51` status `ready` deltaP `21.4401` edge `0.0057` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.3331` n `51` status `ready` deltaP `17.8055` edge `0.0193` maxDD `-0.1532`
- `news_risk_high->fx_1h` score `0.2623` n `51` status `ready` deltaP `6.5487` edge `0.0051` maxDD `-0.1517`
- `news_risk_high->equity_1h` score `-0.1005` n `51` status `ready` deltaP `2.043` edge `0.0357` maxDD `-2.6156`
- `news_risk_high->metal_1h` score `-0.4619` n `51` status `ready` deltaP `-0.8013` edge `-0.0019` maxDD `-0.1665`
- `news_risk_high->index_1h` score `-0.655` n `51` status `ready` deltaP `-5.3511` edge `-0.002` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.586` n `51` status `ready` deltaP `-9.7426` edge `0.0008` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

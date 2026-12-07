# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T17:07:38.667833+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `6123`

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

- `news_risk_high->crypto_major_24h` score `89.0348` n `53` status `ready` deltaP `55.5425` edge `7.2907` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `75.2499` n `53` status `ready` deltaP `57.8813` edge `5.9321` maxDD `-2.7717`
- `market_context_high->crypto_major_4h` score `26.2579` n `33` status `ready` deltaP `51.6953` edge `1.8486` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `22.1494` n `33` status `ready` deltaP `49.5427` edge `1.5155` maxDD `0.0`
- `news_risk_high->equity_24h` score `19.4637` n `53` status `ready` deltaP `42.7771` edge `1.354` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.617` n `53` status `ready` deltaP `32.0841` edge `1.0674` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.0001` n `53` status `ready` deltaP `30.6748` edge `0.7918` maxDD `-3.0365`
- `market_context_high->crypto_major_1h` score `6.0586` n `33` status `ready` deltaP `19.0256` edge `0.4461` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.5802` n `33` status `ready` deltaP `19.3613` edge `0.3833` maxDD `-1.7884`
- `news_risk_high->index_24h` score `5.0774` n `53` status `ready` deltaP `44.0153` edge `0.1439` maxDD `-0.1373`
- `market_context_high->equity_4h` score `4.8152` n `33` status `ready` deltaP `23.0322` edge `0.3001` maxDD `-1.8569`
- `news_risk_high->commodity_4h` score `3.2161` n `53` status `ready` deltaP `38.2594` edge `0.0372` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `3.0064` n `53` status `ready` deltaP `37.0398` edge `0.0219` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.7522` n `53` status `ready` deltaP `11.993` edge `0.2778` maxDD `-8.2723`
- `news_risk_high->commodity_24h` score `2.6463` n `53` status `ready` deltaP `23.6537` edge `0.1132` maxDD `-0.6961`
- `news_risk_high->metal_24h` score `2.5247` n `53` status `ready` deltaP `32.3146` edge `-0.0008` maxDD `-0.0059`
- `news_risk_high->equity_4h` score `1.5728` n `53` status `ready` deltaP `3.1351` edge `0.1689` maxDD `-1.3657`
- `news_risk_high->crypto_alt_1h` score `1.3897` n `53` status `ready` deltaP `5.5248` edge `0.1753` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.2739` n `53` status `ready` deltaP `20.1939` edge `0.0065` maxDD `-0.1305`
- `market_context_high->fx_4h` score `0.9705` n `33` status `ready` deltaP `15.7705` edge `0.0069` maxDD `-0.1598`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

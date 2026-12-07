# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T05:37:37.533804+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `64`

- Symbol pattern count: `6238`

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

- `news_risk_high->crypto_major_24h` score `89.3622` n `53` status `ready` deltaP `53.98` edge `7.3284` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `75.0514` n `53` status `ready` deltaP `56.8396` edge `5.9225` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `15.6123` n `53` status `ready` deltaP `36.8743` edge `1.0724` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.8847` n `53` status `ready` deltaP `34.0658` edge `1.0765` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.1403` n `53` status `ready` deltaP `31.437` edge `0.7984` maxDD `-3.0365`
- `market_context_high->crypto_major_1h` score `5.9531` n `33` status `ready` deltaP `18.2771` edge `0.4423` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.4951` n `33` status `ready` deltaP `18.7625` edge `0.3802` maxDD `-1.7884`
- `news_risk_high->index_24h` score `4.5729` n `53` status `ready` deltaP `40.5431` edge `0.125` maxDD `-0.1373`
- `news_risk_high->fx_4h` score `3.2581` n `53` status `ready` deltaP `39.6313` edge `0.0256` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `3.1955` n `53` status `ready` deltaP `38.1069` edge `0.0365` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.6467` n `53` status `ready` deltaP `11.2445` edge `0.274` maxDD `-8.2723`
- `news_risk_high->commodity_24h` score `2.3221` n `53` status `ready` deltaP `23.3064` edge `0.0885` maxDD `-0.6961`
- `news_risk_high->metal_24h` score `2.2876` n `53` status `ready` deltaP `30.9257` edge `-0.0113` maxDD `-0.0059`
- `news_risk_high->metal_4h` score `1.3759` n `53` status `ready` deltaP `21.1085` edge `0.0089` maxDD `-0.1305`
- `news_risk_high->crypto_alt_1h` score `1.3046` n `53` status `ready` deltaP `4.926` edge `0.1722` maxDD `-6.039`
- `news_risk_high->commodity_1h` score `0.7973` n `53` status `ready` deltaP `12.4732` edge `0.0102` maxDD `-0.1532`
- `news_risk_high->equity_4h` score `0.5122` n `53` status `ready` deltaP `0.5436` edge `0.0978` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.2978` n `53` status `ready` deltaP `6.8721` edge `0.0059` maxDD `-0.1517`
- `market_context_high->commodity_1h` score `0.1875` n `33` status `ready` deltaP `12.7019` edge `-0.017` maxDD `-1.1581`
- `market_context_high->fx_1h` score `-0.0037` n `33` status `ready` deltaP `5.5571` edge `0.0016` maxDD `-0.1294`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

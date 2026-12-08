# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-08T07:22:28.734882+00:00`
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

- `news_risk_high->crypto_major_24h` score `91.8268` n `53` status `ready` deltaP `60.6227` edge `7.4895` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `75.2238` n `53` status `ready` deltaP `54.8249` edge `5.9503` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `21.8459` n `53` status `ready` deltaP `46.6793` edge `1.5265` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `16.0217` n `53` status `ready` deltaP `35.4378` edge `1.1621` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.6509` n `53` status `ready` deltaP `31.8943` edge `0.8379` maxDD `-3.0365`
- `news_risk_high->index_24h` score `6.0866` n `53` status `ready` deltaP `51.7249` edge `0.1766` maxDD `-0.1373`
- `news_risk_high->commodity_24h` score `5.9032` n `53` status `ready` deltaP `33.4358` edge `0.3194` maxDD `-0.6961`
- `news_risk_high->commodity_4h` score `3.7094` n `53` status `ready` deltaP `41.1557` edge `0.059` maxDD `-0.2737`
- `news_risk_high->metal_24h` score `3.1214` n `53` status `ready` deltaP `36.0681` edge `0.0239` maxDD `-0.0059`
- `news_risk_high->fx_4h` score `3.077` n `53` status `ready` deltaP `37.802` edge `0.0227` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.9119` n `53` status `ready` deltaP `11.5439` edge `0.2941` maxDD `-8.2723`
- `news_risk_high->crypto_alt_1h` score `1.4019` n `53` status `ready` deltaP `4.7763` edge `0.1813` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.2418` n `53` status `ready` deltaP `19.4317` edge `0.0089` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.2262` n `53` status `ready` deltaP `16.9642` edge `0.016` maxDD `-0.1532`
- `news_risk_high->equity_4h` score `0.2678` n `53` status `ready` deltaP `2.6778` edge `0.0632` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.1661` n `53` status `ready` deltaP `5.3751` edge `0.0049` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.2695` n `53` status `ready` deltaP `1.2739` edge `0.0003` maxDD `-0.1665`
- `news_risk_high->index_1h` score `-0.7287` n `53` status `ready` deltaP `-6.5134` edge `-0.0037` maxDD `-0.7041`
- `news_risk_high->equity_1h` score `-0.7975` n `53` status `ready` deltaP `-2.4997` edge `0.0079` maxDD `-2.6156`
- `news_risk_high->fx_24h` score `-1.0341` n `53` status `ready` deltaP `-1.6056` edge `0.0173` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

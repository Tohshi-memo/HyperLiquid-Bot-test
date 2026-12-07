# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T18:07:38.943815+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `6132`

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

- `news_risk_high->crypto_major_24h` score `89.3687` n `53` status `ready` deltaP `56.2369` edge `7.3139` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `75.5177` n `53` status `ready` deltaP `58.2285` edge `5.9521` maxDD `-2.7717`
- `market_context_high->crypto_major_4h` score `27.9942` n `30` status `ready` deltaP `54.878` edge `1.967` maxDD `0.0`
- `market_context_high->crypto_alt_4h` score `23.2142` n `30` status `ready` deltaP `49.8476` edge `1.6022` maxDD `0.0`
- `news_risk_high->equity_24h` score `20.0688` n `53` status `ready` deltaP `43.4715` edge `1.3998` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.646` n `53` status `ready` deltaP `32.2365` edge `1.0688` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.0485` n `53` status `ready` deltaP `30.9797` edge `0.7938` maxDD `-3.0365`
- `market_context_high->crypto_major_1h` score `7.8061` n `30` status `ready` deltaP `25.0898` edge `0.5231` maxDD `-1.5217`
- `market_context_high->crypto_alt_1h` score `6.3807` n `30` status `ready` deltaP `22.5449` edge `0.4224` maxDD `-1.6115`
- `market_context_high->equity_4h` score `5.5302` n `30` status `ready` deltaP `27.124` edge `0.3324` maxDD `-1.8569`
- `news_risk_high->index_24h` score `5.1774` n `53` status `ready` deltaP `44.7097` edge `0.1476` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `3.2269` n `53` status `ready` deltaP `38.2594` edge `0.0381` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `2.982` n `53` status `ready` deltaP `36.735` edge `0.0219` maxDD `-0.1304`
- `news_risk_high->commodity_24h` score `2.8362` n `53` status `ready` deltaP `24.3481` edge `0.1244` maxDD `-0.6961`
- `news_risk_high->crypto_major_1h` score `2.7066` n `53` status `ready` deltaP `11.6936` edge `0.276` maxDD `-8.2723`
- `news_risk_high->metal_24h` score `2.5794` n `53` status `ready` deltaP `32.4882` edge `0.0026` maxDD `-0.0059`
- `news_risk_high->equity_4h` score `1.6533` n `53` status `ready` deltaP `3.2875` edge `0.1746` maxDD `-1.3657`
- `news_risk_high->crypto_alt_1h` score `1.3802` n `53` status `ready` deltaP `5.3751` edge `0.1755` maxDD `-6.039`
- `market_context_high->index_4h` score `1.3107` n `30` status `ready` deltaP `13.1809` edge `0.0396` maxDD `-0.1266`
- `news_risk_high->metal_4h` score `1.2811` n `53` status `ready` deltaP `20.1939` edge `0.0071` maxDD `-0.1305`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

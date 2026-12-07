# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T20:37:31.017114+00:00`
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

- `news_risk_high->crypto_major_24h` score `90.2212` n `53` status `ready` deltaP `57.5031` edge `7.3765` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `75.9919` n `53` status `ready` deltaP `58.2911` edge `5.9912` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `21.5903` n `53` status `ready` deltaP `45.1195` edge `1.5156` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.0929` n `53` status `ready` deltaP `33.2185` edge `1.0995` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.3325` n `53` status `ready` deltaP `31.6648` edge `0.8129` maxDD `-3.0365`
- `news_risk_high->index_24h` score `5.4168` n `53` status `ready` deltaP `46.3523` edge `0.1566` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `3.3557` n `53` status `ready` deltaP `38.9392` edge `0.0443` maxDD `-0.2737`
- `news_risk_high->commodity_24h` score `3.3535` n `53` status `ready` deltaP `25.9834` edge `0.1566` maxDD `-0.6961`
- `news_risk_high->fx_4h` score `2.949` n `53` status `ready` deltaP `36.3517` edge `0.0217` maxDD `-0.1304`
- `news_risk_high->metal_24h` score `2.7875` n `53` status `ready` deltaP `33.8151` edge `0.0111` maxDD `-0.0059`
- `news_risk_high->crypto_major_1h` score `2.7198` n `53` status `ready` deltaP `11.6936` edge `0.2771` maxDD `-8.2723`
- `news_risk_high->equity_4h` score `1.873` n `53` status `ready` deltaP `4.4284` edge `0.1853` maxDD `-1.3657`
- `news_risk_high->crypto_alt_1h` score `1.3286` n `53` status `ready` deltaP `5.0757` edge `0.1732` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.2723` n `53` status `ready` deltaP `20.1287` edge `0.0068` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.0249` n `53` status `ready` deltaP `14.8684` edge `0.0132` maxDD `-0.1532`
- `news_risk_high->fx_1h` score `0.1421` n `53` status `ready` deltaP `5.0757` edge `0.0049` maxDD `-0.1517`
- `news_risk_high->equity_1h` score `-0.1751` n `53` status `ready` deltaP `-0.1045` edge `0.0438` maxDD `-2.6156`
- `news_risk_high->metal_1h` score `-0.2587` n `53` status `ready` deltaP `1.4236` edge `0.0002` maxDD `-0.1665`
- `news_risk_high->index_1h` score `-0.6501` n `53` status `ready` deltaP `-5.1661` edge `-0.0026` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.2241` n `53` status `ready` deltaP `-4.8985` edge `0.0149` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

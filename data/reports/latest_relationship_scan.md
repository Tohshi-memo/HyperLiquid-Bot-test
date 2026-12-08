# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-08T23:07:27.904223+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5866`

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

- `news_risk_high->crypto_major_24h` score `91.2131` n `53` status `ready` deltaP `57.4522` edge `7.4595` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `72.0915` n `53` status `ready` deltaP `44.8604` edge `5.7557` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `16.7854` n `53` status `ready` deltaP `39.4785` edge `1.1528` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.3804` n `53` status `ready` deltaP `33.1512` edge `1.1239` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.1539` n `53` status `ready` deltaP `29.9126` edge `0.8097` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.4997` n `53` status `ready` deltaP `40.1467` edge `0.4077` maxDD `-0.6961`
- `news_risk_high->index_24h` score `5.6027` n `53` status `ready` deltaP `46.9667` edge `0.168` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `4.3003` n `53` status `ready` deltaP `42.2104` edge `0.0812` maxDD `-0.0059`
- `news_risk_high->commodity_4h` score `3.92` n `53` status `ready` deltaP `41.613` edge `0.0735` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `2.8909` n `53` status `ready` deltaP `35.8203` edge `0.0204` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.8327` n `53` status `ready` deltaP `11.2445` edge `0.2895` maxDD `-8.2723`
- `news_risk_high->crypto_alt_1h` score `1.4905` n `53` status `ready` deltaP `5.9739` edge `0.1807` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.3167` n `53` status `ready` deltaP `20.8036` edge `0.006` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.2873` n `53` status `ready` deltaP `17.2636` edge `0.0191` maxDD `-0.1532`
- `news_risk_high->equity_4h` score `1.0971` n `53` status `ready` deltaP `4.6595` edge `0.1191` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.178` n `53` status `ready` deltaP `5.5248` edge `0.0049` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.2347` n `53` status `ready` deltaP `1.5733` edge `0.0012` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.3875` n `53` status `ready` deltaP `-0.2542` edge `0.0271` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6399` n `53` status `ready` deltaP `-5.0164` edge `-0.0023` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.4311` n `53` status `ready` deltaP `-7.2295` edge `0.0039` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

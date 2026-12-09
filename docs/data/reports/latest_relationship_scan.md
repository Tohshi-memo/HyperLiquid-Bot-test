# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-09T04:07:27.756247+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5956`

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

- `news_risk_high->crypto_major_24h` score `90.3383` n `53` status `ready` deltaP `55.0217` edge `7.4028` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `71.8787` n `53` status `ready` deltaP `44.166` edge `5.7426` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `17.2781` n `53` status `ready` deltaP `39.6521` edge `1.1927` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.8005` n `53` status `ready` deltaP `35.1329` edge `1.1457` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.6033` n `53` status `ready` deltaP `32.1992` edge `0.8319` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.3293` n `53` status `ready` deltaP `38.9314` edge `0.4016` maxDD `-0.6961`
- `news_risk_high->index_24h` score `5.5117` n `53` status `ready` deltaP `46.0986` edge `0.1662` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.1469` n `53` status `ready` deltaP `45.6826` edge `0.1286` maxDD `-0.0059`
- `news_risk_high->commodity_4h` score `4.2299` n `53` status `ready` deltaP `44.6618` edge `0.079` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.9634` n `53` status `ready` deltaP `11.8433` edge `0.2964` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.7349` n `53` status `ready` deltaP `33.9911` edge `0.0196` maxDD `-0.1304`
- `news_risk_high->crypto_alt_1h` score `1.59` n `53` status `ready` deltaP `6.2733` edge `0.187` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.5179` n `53` status `ready` deltaP `22.328` edge `0.0126` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.4358` n `53` status `ready` deltaP `18.9103` edge `0.0205` maxDD `-0.1532`
- `news_risk_high->equity_4h` score `0.9939` n `53` status `ready` deltaP `4.6595` edge `0.1105` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.1253` n `53` status `ready` deltaP `4.926` edge `0.0045` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.2862` n `53` status `ready` deltaP `0.9745` edge `0.0009` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.3323` n `53` status `ready` deltaP `0.1949` edge `0.0287` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6547` n `53` status `ready` deltaP `-5.3158` edge `-0.0022` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.6818` n `53` status `ready` deltaP `-10.7017` edge `-0.0051` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

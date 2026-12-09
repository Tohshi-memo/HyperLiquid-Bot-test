# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-09T00:07:25.584569+00:00`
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

- `news_risk_high->crypto_major_24h` score `91.0251` n `53` status `ready` deltaP `56.9314` edge `7.4473` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `71.9159` n `53` status `ready` deltaP `44.166` edge `5.7457` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `16.6921` n `53` status `ready` deltaP `38.9577` edge `1.1485` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.3924` n `53` status `ready` deltaP `33.1512` edge `1.1249` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.1539` n `53` status `ready` deltaP `29.9126` edge `0.8097` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.4937` n `53` status `ready` deltaP `40.1467` edge `0.4072` maxDD `-0.6961`
- `news_risk_high->index_24h` score `5.5304` n `53` status `ready` deltaP `46.2722` edge `0.1666` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `4.4459` n `53` status `ready` deltaP `42.9049` edge `0.0887` maxDD `-0.0059`
- `news_risk_high->commodity_4h` score `3.9844` n `53` status `ready` deltaP `42.2228` edge `0.0748` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `2.8641` n `53` status `ready` deltaP `35.5155` edge `0.0202` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.8339` n `53` status `ready` deltaP `11.2445` edge `0.2896` maxDD `-8.2723`
- `news_risk_high->crypto_alt_1h` score `1.4509` n `53` status `ready` deltaP `5.6745` edge `0.1794` maxDD `-6.039`
- `news_risk_high->commodity_1h` score `1.3268` n `53` status `ready` deltaP `17.7127` edge `0.0194` maxDD `-0.1532`
- `news_risk_high->metal_4h` score `1.3107` n `53` status `ready` deltaP `20.8036` edge `0.0055` maxDD `-0.1305`
- `news_risk_high->equity_4h` score `1.0695` n `53` status `ready` deltaP `4.6595` edge `0.1168` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.1397` n `53` status `ready` deltaP `5.0757` edge `0.0047` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.2359` n `53` status `ready` deltaP `1.5733` edge `0.0011` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.2868` n `53` status `ready` deltaP `0.3446` edge `0.0315` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6026` n `53` status `ready` deltaP `-4.4176` edge `-0.0015` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.4781` n `53` status `ready` deltaP `-7.9239` edge `0.0025` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-09T01:52:30.177138+00:00`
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

- `news_risk_high->crypto_major_24h` score `90.6027` n `53` status `ready` deltaP `55.7161` edge `7.4202` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `71.6706` n `53` status `ready` deltaP `43.1243` edge `5.7322` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `16.5735` n `53` status `ready` deltaP `38.0896` edge `1.1444` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.5361` n `53` status `ready` deltaP `33.9134` edge `1.1318` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.3305` n `53` status `ready` deltaP `30.9797` edge `0.8173` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.4733` n `53` status `ready` deltaP `40.1467` edge `0.4055` maxDD `-0.6961`
- `news_risk_high->index_24h` score `5.4159` n `53` status `ready` deltaP `45.2306` edge `0.164` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `4.7075` n `53` status `ready` deltaP `44.1201` edge `0.1024` maxDD `-0.0059`
- `news_risk_high->commodity_4h` score `4.0913` n `53` status `ready` deltaP `43.2898` edge `0.0766` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.8327` n `53` status `ready` deltaP `11.2445` edge `0.2895` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.7727` n `53` status `ready` deltaP `34.4484` edge `0.0197` maxDD `-0.1304`
- `news_risk_high->crypto_alt_1h` score `1.4521` n `53` status `ready` deltaP `5.5248` edge `0.1805` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.4235` n `53` status `ready` deltaP `21.7183` edge `0.0088` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.4083` n `53` status `ready` deltaP `18.6109` edge `0.0202` maxDD `-0.1532`
- `news_risk_high->equity_4h` score `0.9915` n `53` status `ready` deltaP `4.6595` edge `0.1103` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.1133` n `53` status `ready` deltaP `4.7763` edge `0.0045` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.2766` n `53` status `ready` deltaP `1.1242` edge `0.0007` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.3215` n `53` status `ready` deltaP `0.1949` edge `0.0296` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6275` n `53` status `ready` deltaP `-4.8667` edge `-0.0017` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.5671` n `53` status `ready` deltaP `-9.1392` edge `-0.0008` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

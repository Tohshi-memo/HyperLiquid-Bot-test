# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T18:37:38.002557+00:00`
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

- `news_risk_high->crypto_major_24h` score `89.4815` n `53` status `ready` deltaP `56.2369` edge `7.3233` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `75.6077` n `53` status `ready` deltaP `58.2285` edge `5.9596` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `20.3582` n `53` status `ready` deltaP `43.8188` edge `1.4216` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.6448` n `53` status `ready` deltaP `32.2365` edge `1.0687` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.0437` n `53` status `ready` deltaP `30.9797` edge `0.7934` maxDD `-3.0365`
- `news_risk_high->index_24h` score `5.2244` n `53` status `ready` deltaP `45.057` edge `0.1492` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `3.2329` n `53` status `ready` deltaP `38.2594` edge `0.0386` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `2.9808` n `53` status `ready` deltaP `36.735` edge `0.0218` maxDD `-0.1304`
- `news_risk_high->commodity_24h` score `2.9348` n `53` status `ready` deltaP `24.6953` edge `0.1303` maxDD `-0.6961`
- `news_risk_high->crypto_major_1h` score `2.6311` n `53` status `ready` deltaP `11.3942` edge `0.2717` maxDD `-8.2723`
- `news_risk_high->metal_24h` score `2.5974` n `53` status `ready` deltaP `32.4882` edge `0.0041` maxDD `-0.0059`
- `news_risk_high->equity_4h` score `1.6631` n `53` status `ready` deltaP `3.44` edge `0.1744` maxDD `-1.3657`
- `news_risk_high->crypto_alt_1h` score `1.307` n `53` status `ready` deltaP `5.0757` edge `0.1714` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.2823` n `53` status `ready` deltaP `20.1939` edge `0.0072` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `0.9482` n `53` status `ready` deltaP `14.1199` edge `0.0118` maxDD `-0.1532`
- `news_risk_high->fx_1h` score `0.1673` n `53` status `ready` deltaP `5.3751` edge `0.005` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.176` n `53` status `ready` deltaP `2.3218` edge `0.0011` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.2386` n `53` status `ready` deltaP `-0.5536` edge `0.0415` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6579` n `53` status `ready` deltaP `-5.3158` edge `-0.0026` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.3075` n `53` status `ready` deltaP `-6.1878` edge `0.0128` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

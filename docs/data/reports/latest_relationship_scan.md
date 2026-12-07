# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T18:22:33.006622+00:00`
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

- `news_risk_high->crypto_major_24h` score `89.4143` n `53` status `ready` deltaP `56.2369` edge `7.3177` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `75.5573` n `53` status `ready` deltaP `58.2285` edge `5.9554` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `20.2111` n `53` status `ready` deltaP `43.6452` edge `1.4105` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.6484` n `53` status `ready` deltaP `32.2365` edge `1.069` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.0521` n `53` status `ready` deltaP `30.9797` edge `0.7941` maxDD `-3.0365`
- `news_risk_high->index_24h` score `5.2009` n `53` status `ready` deltaP `44.8834` edge `0.1484` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `3.2293` n `53` status `ready` deltaP `38.2594` edge `0.0383` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `2.9808` n `53` status `ready` deltaP `36.735` edge `0.0218` maxDD `-0.1304`
- `news_risk_high->commodity_24h` score `2.8861` n `53` status `ready` deltaP `24.5217` edge `0.1274` maxDD `-0.6961`
- `news_risk_high->crypto_major_1h` score `2.6683` n `53` status `ready` deltaP `11.5439` edge `0.2738` maxDD `-8.2723`
- `news_risk_high->metal_24h` score `2.589` n `53` status `ready` deltaP `32.4882` edge `0.0034` maxDD `-0.0059`
- `news_risk_high->equity_4h` score `1.6799` n `53` status `ready` deltaP `3.44` edge `0.1758` maxDD `-1.3657`
- `news_risk_high->crypto_alt_1h` score `1.3466` n `53` status `ready` deltaP `5.2254` edge `0.1737` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.2823` n `53` status `ready` deltaP `20.1939` edge `0.0072` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `0.9518` n `53` status `ready` deltaP `14.1199` edge `0.0121` maxDD `-0.1532`
- `news_risk_high->fx_1h` score `0.1673` n `53` status `ready` deltaP `5.3751` edge `0.005` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.1617` n `53` status `ready` deltaP `2.4715` edge `0.0013` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.2135` n `53` status `ready` deltaP `-0.4039` edge `0.0426` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6493` n `53` status `ready` deltaP `-5.1661` edge `-0.0025` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.3189` n `53` status `ready` deltaP `-6.3614` edge `0.0125` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

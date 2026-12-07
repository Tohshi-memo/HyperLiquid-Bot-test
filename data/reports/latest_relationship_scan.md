# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T20:07:32.283102+00:00`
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

- `news_risk_high->crypto_major_24h` score `89.9775` n `53` status `ready` deltaP `57.1565` edge `7.3585` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `75.8389` n `53` status `ready` deltaP `58.1178` edge `5.9796` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `21.2613` n `53` status `ready` deltaP `44.7729` edge `1.4905` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.9654` n `53` status `ready` deltaP `32.9141` edge `1.0909` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.2531` n `53` status `ready` deltaP `31.5126` edge `0.8073` maxDD `-3.0365`
- `news_risk_high->index_24h` score `5.3651` n `53` status `ready` deltaP `46.0057` edge `0.1546` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `3.3303` n `53` status `ready` deltaP `38.787` edge `0.0432` maxDD `-0.2737`
- `news_risk_high->commodity_24h` score `3.2393` n `53` status `ready` deltaP `25.6368` edge `0.1494` maxDD `-0.6961`
- `news_risk_high->fx_4h` score `2.9733` n `53` status `ready` deltaP `36.6561` edge `0.0217` maxDD `-0.1304`
- `news_risk_high->metal_24h` score `2.7406` n `53` status `ready` deltaP `33.4685` edge `0.0095` maxDD `-0.0059`
- `news_risk_high->crypto_major_1h` score `2.6641` n `53` status `ready` deltaP `11.4618` edge `0.274` maxDD `-8.2723`
- `news_risk_high->equity_4h` score `1.8211` n `53` status `ready` deltaP `4.124` edge `0.183` maxDD `-1.3657`
- `news_risk_high->metal_4h` score `1.3051` n `53` status `ready` deltaP `20.4331` edge `0.0075` maxDD `-0.1305`
- `news_risk_high->crypto_alt_1h` score `1.2804` n `53` status `ready` deltaP `4.8481` edge `0.1707` maxDD `-6.039`
- `news_risk_high->commodity_1h` score `1.004` n `53` status `ready` deltaP `14.6375` edge `0.013` maxDD `-0.1532`
- `news_risk_high->fx_1h` score `0.161` n `53` status `ready` deltaP `5.2966` edge `0.005` maxDD `-0.1517`
- `news_risk_high->equity_1h` score `-0.2001` n `53` status `ready` deltaP `-0.3272` edge `0.0432` maxDD `-2.6156`
- `news_risk_high->metal_1h` score `-0.238` n `53` status `ready` deltaP `1.6527` edge `0.0004` maxDD `-0.1665`
- `news_risk_high->index_1h` score `-0.6454` n `53` status `ready` deltaP `-5.0907` edge `-0.0025` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.2468` n `53` status `ready` deltaP `-5.2451` edge `0.0143` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

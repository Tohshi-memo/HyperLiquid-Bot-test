# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T00:22:27.588777+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `10746`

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

- `news_risk_high->unknown_4h` score `721.0086` n `39` status `ready` deltaP `-0.6801` edge `60.0958` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `541.1359` n `52` status `ready` deltaP `2.6042` edge `45.0773` maxDD `0.0`
- `market_context_high->unknown_4h` score `218.3681` n `57` status `ready` deltaP `5.2578` edge `18.1728` maxDD `-0.5073`
- `market_context_high->unknown_1h` score `71.5941` n `57` status `ready` deltaP `4.1444` edge `5.9456` maxDD `-0.231`
- `market_context_high->equity_24h` score `15.5669` n `52` status `ready` deltaP `29.1667` edge `1.1028` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `14.2669` n `52` status `ready` deltaP `31.704` edge `1.0036` maxDD `-0.7506`
- `market_context_high->crypto_major_24h` score `5.808` n `52` status `ready` deltaP `14.5566` edge `0.6336` maxDD `-16.7312`
- `market_context_high->crypto_alt_4h` score `2.9981` n `57` status `ready` deltaP `13.0028` edge `0.2496` maxDD `-3.5821`
- `market_context_high->metal_24h` score `2.8923` n `52` status `ready` deltaP `19.9119` edge `0.1553` maxDD `-1.0949`
- `market_context_high->index_24h` score `2.2952` n `52` status `ready` deltaP `21.0604` edge `0.0896` maxDD `-0.432`
- `market_context_high->crypto_major_4h` score `2.0096` n `57` status `ready` deltaP `7.2075` edge `0.4751` maxDD `-13.5743`
- `market_context_high->metal_4h` score `1.722` n `57` status `ready` deltaP `16.3618` edge `0.0592` maxDD `-0.3158`
- `news_risk_high->metal_4h` score `1.6323` n `39` status `ready` deltaP `21.49` edge `0.0269` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `1.5395` n `57` status `ready` deltaP `13.0922` edge `0.0836` maxDD `-2.0741`
- `market_context_high->fx_4h` score `1.4125` n `57` status `ready` deltaP `19.7208` edge `0.0174` maxDD `-0.1598`
- `news_risk_high->commodity_4h` score `1.1773` n `39` status `ready` deltaP `19.0627` edge `0.057` maxDD `-0.3182`
- `market_context_high->fx_24h` score `1.0609` n `52` status `ready` deltaP `22.7698` edge `0.0214` maxDD `-0.3081`
- `news_risk_high->fx_4h` score `0.8396` n `39` status `ready` deltaP `15.2674` edge `0.0028` maxDD `-0.1029`
- `market_context_high->crypto_major_1h` score `0.6629` n `57` status `ready` deltaP `4.0446` edge `0.1259` maxDD `-2.4297`
- `market_context_high->commodity_1h` score `0.4093` n `57` status `ready` deltaP `13.9248` edge `0.001` maxDD `-1.4446`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

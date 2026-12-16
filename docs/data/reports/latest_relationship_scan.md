# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T12:07:27.868474+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8790`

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

- `news_risk_high->unknown_4h` score `782.5761` n `39` status `ready` deltaP `2.3687` edge `65.2061` maxDD `-0.2437`
- `market_context_high->unknown_1h` score `220.2765` n `31` status `ready` deltaP `0.3381` edge `18.3733` maxDD `-0.534`
- `news_risk_high->unknown_24h` score `73.1055` n `39` status `ready` deltaP `-2.8312` edge `6.1207` maxDD `-0.1095`
- `news_risk_high->commodity_24h` score `4.7492` n `39` status `ready` deltaP `41.5064` edge `0.3584` maxDD `-0.4321`
- `news_risk_high->metal_4h` score `1.9416` n `39` status `ready` deltaP `23.1669` edge `0.0415` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `1.7642` n `31` status `ready` deltaP `26.0575` edge `0.0755` maxDD `-0.8425`
- `news_risk_high->fx_4h` score `1.189` n `39` status `ready` deltaP `19.2308` edge `0.0055` maxDD `-0.1029`
- `news_risk_high->commodity_4h` score `0.8922` n `39` status `ready` deltaP `15.7091` edge `0.0428` maxDD `-0.3182`
- `market_context_high->commodity_1h` score `0.8853` n `31` status `ready` deltaP `17.6598` edge `0.0182` maxDD `-0.4615`
- `news_risk_high->metal_1h` score `0.468` n `39` status `ready` deltaP `11.5193` edge `0.0089` maxDD `-0.056`
- `market_context_high->metal_1h` score `-0.0781` n `31` status `ready` deltaP `4.1578` edge `0.0153` maxDD `-0.243`
- `market_context_high->equity_1h` score `-0.3697` n `31` status `ready` deltaP `-0.8644` edge `0.0141` maxDD `-0.798`
- `news_risk_high->commodity_1h` score `-0.4214` n `39` status `ready` deltaP `-5.8307` edge `0.0076` maxDD `-0.1536`
- `market_context_high->crypto_major_1h` score `-0.6325` n `31` status `ready` deltaP `1.0141` edge `0.0084` maxDD `-2.4297`
- `news_risk_high->fx_1h` score `-0.6537` n `39` status `ready` deltaP `-6.8786` edge `0.0007` maxDD `-0.0917`
- `news_risk_high->crypto_major_4h` score `-0.6651` n `39` status `ready` deltaP `11.4682` edge `0.0154` maxDD `-10.1694`
- `news_risk_high->index_1h` score `-0.7261` n `39` status `ready` deltaP `-1.7504` edge `-0.0009` maxDD `-0.1687`
- `market_context_high->index_1h` score `-0.8627` n `31` status `ready` deltaP `-2.7429` edge `0.0018` maxDD `-0.0993`
- `market_context_high->fx_1h` score `-1.4151` n `31` status `ready` deltaP `-9.1945` edge `-0.0106` maxDD `-0.3491`
- `news_risk_high->equity_1h` score `-1.7396` n `39` status `ready` deltaP `-5.6618` edge `-0.035` maxDD `-1.7778`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

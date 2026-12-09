# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-09T18:52:38.326701+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `104`

- Symbol pattern count: `9493`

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

- `news_risk_high->crypto_major_24h` score `86.3949` n `50` status `ready` deltaP `52.2431` edge `7.0099` maxDD `-11.3557`
- `news_risk_high->crypto_alt_24h` score `72.007` n `50` status `ready` deltaP `45.7431` edge `5.7246` maxDD `-1.9841`
- `market_context_high->crypto_major_4h` score `22.8661` n `31` status `ready` deltaP `52.5915` edge `1.5549` maxDD `0.0`
- `news_risk_high->equity_24h` score `20.0565` n `50` status `ready` deltaP `46.2569` edge `1.3802` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.2876` n `50` status `ready` deltaP `30.5915` edge `1.0457` maxDD `-3.3878`
- `news_risk_high->crypto_alt_4h` score `11.2799` n `50` status `ready` deltaP `31.0671` edge `0.8125` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `10.7027` n `31` status `ready` deltaP `31.7123` edge `0.7312` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.1935` n `50` status `ready` deltaP `39.8819` edge `0.3825` maxDD `-0.5806`
- `news_risk_high->index_24h` score `6.1056` n `50` status `ready` deltaP `51.7222` edge `0.1782` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.9891` n `50` status `ready` deltaP `51.125` edge `0.1625` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `5.2195` n `31` status `ready` deltaP `18.1089` edge `0.3429` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.2098` n `50` status `ready` deltaP `45.2805` edge `0.0732` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.7622` n `50` status `ready` deltaP `11.5928` edge `0.2813` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.322` n `50` status `ready` deltaP `29.5793` edge `0.0146` maxDD `-0.1304`
- `market_context_high->fx_4h` score `1.8151` n `31` status `ready` deltaP `22.9987` edge `0.0291` maxDD `-0.1598`
- `news_risk_high->crypto_alt_1h` score `1.7447` n `50` status `ready` deltaP `7.7425` edge `0.1901` maxDD `-6.039`
- `market_context_high->index_4h` score `1.5797` n `31` status `ready` deltaP `19.7236` edge `0.0184` maxDD `-0.1266`
- `news_risk_high->metal_4h` score `1.5283` n `50` status `ready` deltaP `22.189` edge `0.0144` maxDD `-0.1305`
- `market_context_high->equity_4h` score `1.3929` n `31` status `ready` deltaP `15.2783` edge `0.0666` maxDD `-1.8569`
- `market_context_high->crypto_alt_1h` score `1.3248` n `31` status `ready` deltaP `-1.0962` edge `0.1548` maxDD `-1.6343`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

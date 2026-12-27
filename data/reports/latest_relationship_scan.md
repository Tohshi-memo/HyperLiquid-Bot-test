# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T02:07:33.022758+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11773`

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

- `news_risk_high->unknown_24h` score `951.4285` n `49` status `ready` deltaP `6.5858` edge `79.2418` maxDD `0.0`
- `news_risk_high->unknown_1h` score `19.7977` n `74` status `ready` deltaP `-3.3581` edge `1.6998` maxDD `-1.2083`
- `market_context_high->equity_24h` score `7.0333` n `88` status `ready` deltaP `30.538` edge `0.6243` maxDD `-17.009`
- `market_context_high->index_24h` score `2.8733` n `88` status `ready` deltaP `34.9082` edge `0.0514` maxDD `-1.2412`
- `market_context_high->metal_24h` score `1.7333` n `88` status `ready` deltaP `21.1202` edge `0.1031` maxDD `-3.6233`
- `news_risk_high->fx_24h` score `1.2485` n `49` status `ready` deltaP `18.7812` edge `0.0177` maxDD `-0.1095`
- `news_risk_high->metal_24h` score `1.2285` n `49` status `ready` deltaP `25.4802` edge `-0.0264` maxDD `-0.2877`
- `news_risk_high->metal_4h` score `1.1985` n `74` status `ready` deltaP `21.5392` edge `-0.0005` maxDD `-0.4576`
- `news_risk_high->fx_4h` score `0.7635` n `74` status `ready` deltaP `17.5882` edge `0.0043` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6401` n `74` status `ready` deltaP `11.5593` edge `0.0021` maxDD `-0.0655`
- `news_risk_high->commodity_24h` score `0.4099` n `49` status `ready` deltaP `14.0841` edge `0.0624` maxDD `-1.9659`
- `news_risk_high->metal_1h` score `0.1975` n `74` status `ready` deltaP `7.6671` edge `-0.0022` maxDD `-0.221`
- `market_context_high->index_4h` score `-0.053` n `113` status `ready` deltaP `7.0351` edge `0.0138` maxDD `-0.7333`
- `market_context_high->index_1h` score `-0.0718` n `125` status `ready` deltaP `9.1485` edge `0.0014` maxDD `-0.7271`
- `market_context_high->metal_4h` score `-0.083` n `113` status `ready` deltaP `5.5741` edge `0.0147` maxDD `-2.3332`
- `market_context_high->metal_1h` score `-0.1551` n `125` status `ready` deltaP `5.2563` edge `0.0071` maxDD `-0.9622`
- `news_risk_high->crypto_alt_1h` score `-0.1986` n `74` status `ready` deltaP `6.1499` edge `0.0321` maxDD `-3.8849`
- `market_context_high->equity_4h` score `-0.2304` n `113` status `ready` deltaP `6.9164` edge `0.1096` maxDD `-8.4862`
- `news_risk_high->index_1h` score `-0.3255` n `74` status `ready` deltaP `-1.9542` edge `-0.0015` maxDD `-0.1763`
- `market_context_high->crypto_major_4h` score `-0.52` n `113` status `ready` deltaP `8.8685` edge `0.0571` maxDD `-8.0977`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

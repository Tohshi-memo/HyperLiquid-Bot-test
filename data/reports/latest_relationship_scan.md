# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T02:22:45.646212+00:00`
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

- `news_risk_high->unknown_24h` score `947.5633` n `50` status `ready` deltaP `6.5858` edge `78.9197` maxDD `0.0`
- `news_risk_high->unknown_1h` score `19.7797` n `74` status `ready` deltaP `-3.5078` edge `1.6993` maxDD `-1.2083`
- `market_context_high->equity_24h` score `7.2588` n `87` status `ready` deltaP `31.3313` edge `0.6378` maxDD `-17.009`
- `market_context_high->index_24h` score `3.011` n `87` status `ready` deltaP `35.8094` edge `0.0527` maxDD `-1.2412`
- `market_context_high->metal_24h` score `1.7028` n `87` status `ready` deltaP `20.859` edge `0.1023` maxDD `-3.6233`
- `news_risk_high->metal_24h` score `1.259` n `50` status `ready` deltaP `25.8475` edge `-0.0263` maxDD `-0.2877`
- `news_risk_high->metal_4h` score `1.1851` n `74` status `ready` deltaP `21.3868` edge `-0.0006` maxDD `-0.4576`
- `news_risk_high->fx_24h` score `1.0756` n `50` status `ready` deltaP `17.3934` edge `0.017` maxDD `-0.1327`
- `news_risk_high->fx_4h` score `0.7635` n `74` status `ready` deltaP `17.5882` edge `0.0043` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6401` n `74` status `ready` deltaP `11.5593` edge `0.0021` maxDD `-0.0655`
- `news_risk_high->commodity_24h` score `0.2925` n `50` status `ready` deltaP `12.8596` edge `0.0607` maxDD `-2.0478`
- `news_risk_high->metal_1h` score `0.1897` n `74` status `ready` deltaP `7.5174` edge `-0.0022` maxDD `-0.221`
- `market_context_high->index_4h` score `-0.0134` n `113` status `ready` deltaP `7.7676` edge `0.014` maxDD `-0.7333`
- `market_context_high->metal_4h` score `-0.0425` n `113` status `ready` deltaP `6.3067` edge `0.015` maxDD `-2.3332`
- `market_context_high->index_1h` score `-0.0718` n `125` status `ready` deltaP `9.1485` edge `0.0014` maxDD `-0.7271`
- `market_context_high->metal_1h` score `-0.1205` n `125` status `ready` deltaP `5.9066` edge `0.0072` maxDD `-0.9622`
- `market_context_high->equity_4h` score `-0.1571` n `113` status `ready` deltaP `7.649` edge `0.1117` maxDD `-8.2932`
- `news_risk_high->crypto_alt_1h` score `-0.2048` n `74` status `ready` deltaP `6.1499` edge `0.0313` maxDD `-3.8849`
- `news_risk_high->index_1h` score `-0.3255` n `74` status `ready` deltaP `-1.9542` edge `-0.0015` maxDD `-0.1763`
- `market_context_high->crypto_major_4h` score `-0.436` n `113` status `ready` deltaP `8.8685` edge `0.0641` maxDD `-8.0977`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

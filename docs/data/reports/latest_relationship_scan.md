# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T00:52:50.167322+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11920`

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

- `news_risk_high->unknown_24h` score `972.0997` n `44` status `ready` deltaP `6.5858` edge `80.9644` maxDD `0.0`
- `news_risk_high->unknown_1h` score `19.6693` n `74` status `ready` deltaP `-3.3581` edge `1.6891` maxDD `-1.2083`
- `market_context_high->equity_24h` score `5.9545` n `93` status `ready` deltaP `26.8836` edge `0.5796` maxDD `-17.009`
- `market_context_high->index_24h` score `2.371` n `93` status `ready` deltaP `31.5946` edge `0.0483` maxDD `-1.2412`
- `news_risk_high->fx_24h` score `2.0749` n `44` status `ready` deltaP `26.6661` edge `0.0207` maxDD `-0.0452`
- `market_context_high->metal_24h` score `1.8827` n `93` status `ready` deltaP `22.3421` edge `0.1074` maxDD `-3.6233`
- `news_risk_high->metal_4h` score `1.2631` n `74` status `ready` deltaP `22.3014` edge `-0.0002` maxDD `-0.4576`
- `news_risk_high->commodity_24h` score `1.0609` n `44` status `ready` deltaP `21.0414` edge `0.073` maxDD `-1.514`
- `news_risk_high->metal_24h` score `1.0435` n `44` status `ready` deltaP `23.393` edge `-0.0279` maxDD `-0.2877`
- `news_risk_high->fx_4h` score `0.7635` n `74` status `ready` deltaP `17.5882` edge `0.0043` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6401` n `74` status `ready` deltaP `11.5593` edge `0.0021` maxDD `-0.0655`
- `news_risk_high->metal_1h` score `0.2294` n `74` status `ready` deltaP `8.2659` edge `-0.0021` maxDD `-0.221`
- `market_context_high->index_1h` score `-0.174` n `125` status `ready` deltaP `7.1976` edge `0.0013` maxDD `-0.7271`
- `news_risk_high->crypto_alt_1h` score `-0.2056` n `74` status `ready` deltaP `6.0002` edge `0.0322` maxDD `-3.8849`
- `news_risk_high->index_1h` score `-0.3014` n `74` status `ready` deltaP `-1.5051` edge `-0.0014` maxDD `-0.1763`
- `market_context_high->index_4h` score `-0.3842` n `113` status `ready` deltaP `3.3725` edge `0.013` maxDD `-0.7333`
- `market_context_high->metal_1h` score `-0.4227` n `125` status `ready` deltaP `2.6551` edge `0.0068` maxDD `-0.9622`
- `news_risk_high->crypto_major_1h` score `-0.6177` n `74` status `ready` deltaP `2.7068` edge `-0.0022` maxDD `-5.2699`
- `market_context_high->equity_4h` score `-0.6207` n `113` status `ready` deltaP `3.2538` edge `0.0983` maxDD `-9.6323`
- `market_context_high->commodity_4h` score `-0.6798` n `113` status `ready` deltaP `4.0039` edge `-0.0074` maxDD `-2.8494`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T01:37:32.164178+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11803`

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

- `news_risk_high->unknown_24h` score `959.3185` n `47` status `ready` deltaP `6.5858` edge `79.8993` maxDD `0.0`
- `news_risk_high->unknown_1h` score `19.8073` n `74` status `ready` deltaP `-3.3581` edge `1.7006` maxDD `-1.2083`
- `market_context_high->equity_24h` score `6.5619` n `90` status `ready` deltaP `29.016` edge `0.6035` maxDD `-17.009`
- `market_context_high->index_24h` score `2.6147` n `90` status `ready` deltaP `33.1658` edge `0.0498` maxDD `-1.2412`
- `market_context_high->metal_24h` score `1.8037` n `90` status `ready` deltaP `21.6253` edge `0.1056` maxDD `-3.6233`
- `news_risk_high->fx_24h` score `1.6068` n `47` status `ready` deltaP `21.7338` edge `0.0191` maxDD `-0.0738`
- `news_risk_high->metal_4h` score `1.2241` n `74` status `ready` deltaP `21.8441` edge `-0.0004` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `1.1635` n `47` status `ready` deltaP `24.6986` edge `-0.0266` maxDD `-0.2877`
- `news_risk_high->fx_4h` score `0.7635` n `74` status `ready` deltaP `17.5882` edge `0.0043` maxDD `-0.3012`
- `news_risk_high->commodity_24h` score `0.65` n `47` status `ready` deltaP `16.6894` edge `0.0657` maxDD `-1.8238`
- `news_risk_high->fx_1h` score `0.6281` n `74` status `ready` deltaP `11.4096` edge `0.0021` maxDD `-0.0655`
- `news_risk_high->metal_1h` score `0.2138` n `74` status `ready` deltaP `7.9665` edge `-0.0021` maxDD `-0.221`
- `market_context_high->index_1h` score `-0.0718` n `125` status `ready` deltaP `9.1485` edge `0.0014` maxDD `-0.7271`
- `market_context_high->index_4h` score `-0.1308` n `113` status `ready` deltaP `5.5701` edge `0.0136` maxDD `-0.7333`
- `news_risk_high->crypto_alt_1h` score `-0.1791` n `74` status `ready` deltaP `6.2996` edge `0.0336` maxDD `-3.8849`
- `market_context_high->metal_4h` score `-0.2288` n `113` status `ready` deltaP `4.1091` edge `0.0141` maxDD `-2.3332`
- `market_context_high->metal_1h` score `-0.2877` n `125` status `ready` deltaP `3.9557` edge `0.0071` maxDD `-0.9622`
- `news_risk_high->index_1h` score `-0.3255` n `74` status `ready` deltaP `-1.9542` edge `-0.0015` maxDD `-0.1763`
- `market_context_high->equity_4h` score `-0.3833` n `113` status `ready` deltaP `5.4514` edge `0.105` maxDD `-8.9051`
- `news_risk_high->crypto_major_1h` score `-0.5936` n `74` status `ready` deltaP `3.0062` edge `-0.0011` maxDD `-5.2699`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

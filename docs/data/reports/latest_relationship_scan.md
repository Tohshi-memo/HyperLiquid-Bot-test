# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T07:52:31.400418+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11557`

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

- `news_risk_high->unknown_24h` score `953.0333` n `57` status `ready` deltaP `6.7708` edge `79.3743` maxDD `0.0`
- `market_context_high->unknown_4h` score `53.4857` n `113` status `ready` deltaP `3.9256` edge `4.4399` maxDD `-0.3812`
- `market_context_high->equity_24h` score `8.2981` n `65` status `ready` deltaP `34.5433` edge `0.703` maxDD `-17.009`
- `news_risk_high->unknown_1h` score `4.379` n `74` status `ready` deltaP `-4.1066` edge `0.4199` maxDD `-1.2083`
- `market_context_high->index_24h` score `3.2609` n `65` status `ready` deltaP `38.4829` edge `0.0557` maxDD `-1.2412`
- `news_risk_high->metal_24h` score `1.5296` n `57` status `ready` deltaP `28.1341` edge `-0.019` maxDD `-0.2877`
- `market_context_high->equity_4h` score `1.3412` n `113` status `ready` deltaP `16.4391` edge `0.1323` maxDD `-7.0771`
- `news_risk_high->metal_4h` score `1.0779` n `74` status `ready` deltaP `20.1672` edge `-0.0014` maxDD `-0.4576`
- `market_context_high->metal_24h` score `0.7624` n `65` status `ready` deltaP `13.1544` edge `0.1095` maxDD `-3.6233`
- `news_risk_high->fx_4h` score `0.7537` n `74` status `ready` deltaP `17.4357` edge `0.0045` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6257` n `74` status `ready` deltaP `11.4096` edge `0.0019` maxDD `-0.0655`
- `market_context_high->metal_1h` score `0.5089` n `125` status `ready` deltaP `14.3605` edge `0.0087` maxDD `-0.9622`
- `market_context_high->metal_4h` score `0.4502` n `113` status `ready` deltaP `12.1667` edge `0.0189` maxDD `-2.3332`
- `market_context_high->index_1h` score `0.1013` n `125` status `ready` deltaP `11.7497` edge `0.0017` maxDD `-0.7271`
- `news_risk_high->metal_1h` score `0.0862` n `74` status `ready` deltaP `5.5713` edge `-0.0025` maxDD `-0.221`
- `news_risk_high->fx_24h` score `-0.0505` n `57` status `ready` deltaP `8.9547` edge `0.0106` maxDD `-0.2941`
- `market_context_high->index_4h` score `-0.1452` n `113` status `ready` deltaP `3.3725` edge `0.0139` maxDD `-0.7333`
- `news_risk_high->commodity_24h` score `-0.2897` n `57` status `ready` deltaP `8.1872` edge `0.0542` maxDD `-2.6739`
- `news_risk_high->crypto_alt_1h` score `-0.3038` n `74` status `ready` deltaP `5.102` edge `0.0256` maxDD `-3.8849`
- `news_risk_high->index_1h` score `-0.3574` n `74` status `ready` deltaP `-2.553` edge `-0.0016` maxDD `-0.1763`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

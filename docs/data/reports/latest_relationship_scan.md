# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T03:07:33.688731+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11743`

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

- `news_risk_high->unknown_24h` score `939.5833` n `51` status `ready` deltaP `6.5858` edge `78.2547` maxDD `0.0`
- `news_risk_high->unknown_1h` score `19.7629` n `74` status `ready` deltaP `-3.5078` edge `1.6979` maxDD `-1.2083`
- `market_context_high->equity_24h` score `7.9294` n `84` status `ready` deltaP `33.8491` edge `0.6769` maxDD `-17.009`
- `market_context_high->index_24h` score `3.2808` n `84` status `ready` deltaP `38.642` edge `0.0563` maxDD `-1.2412`
- `news_risk_high->metal_24h` score `1.2993` n `51` status `ready` deltaP `26.2004` edge `-0.0253` maxDD `-0.2877`
- `news_risk_high->metal_4h` score `1.1461` n `74` status `ready` deltaP `20.9294` edge `-0.0008` maxDD `-0.4576`
- `market_context_high->metal_24h` score `1.04` n `84` status `ready` deltaP `20.038` edge `0.0992` maxDD `-3.6233`
- `news_risk_high->fx_24h` score `0.9013` n `51` status `ready` deltaP `16.0601` edge `0.016` maxDD `-0.1698`
- `news_risk_high->fx_4h` score `0.7635` n `74` status `ready` deltaP `17.5882` edge `0.0043` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6401` n `74` status `ready` deltaP `11.5593` edge `0.0021` maxDD `-0.0655`
- `news_risk_high->commodity_24h` score `0.1893` n `51` status `ready` deltaP `11.8564` edge `0.0593` maxDD `-2.1263`
- `news_risk_high->metal_1h` score `0.1663` n `74` status `ready` deltaP `7.0683` edge `-0.0022` maxDD `-0.221`
- `market_context_high->metal_4h` score `0.0795` n `113` status `ready` deltaP `8.5042` edge `0.016` maxDD `-2.3332`
- `market_context_high->index_4h` score `0.0255` n `113` status `ready` deltaP `8.5002` edge `0.0141` maxDD `-0.7333`
- `market_context_high->equity_4h` score `-0.025` n `113` status `ready` deltaP `9.114` edge `0.1161` maxDD `-8.0722`
- `market_context_high->metal_1h` score `-0.0257` n `125` status `ready` deltaP `7.8575` edge `0.0075` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.071` n `125` status `ready` deltaP `9.1485` edge `0.0015` maxDD `-0.7271`
- `market_context_high->crypto_major_4h` score `-0.1888` n `113` status `ready` deltaP `8.8685` edge `0.0847` maxDD `-8.0977`
- `news_risk_high->crypto_alt_1h` score `-0.2243` n `74` status `ready` deltaP `6.1499` edge `0.0288` maxDD `-3.8849`
- `news_risk_high->index_1h` score `-0.3255` n `74` status `ready` deltaP `-1.9542` edge `-0.0015` maxDD `-0.1763`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

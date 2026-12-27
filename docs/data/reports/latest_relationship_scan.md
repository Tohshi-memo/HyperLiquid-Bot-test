# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T02:52:33.298049+00:00`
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

- `news_risk_high->unknown_24h` score `941.6725` n `51` status `ready` deltaP `6.5858` edge `78.4288` maxDD `0.0`
- `news_risk_high->unknown_1h` score `19.7725` n `74` status `ready` deltaP `-3.5078` edge `1.6987` maxDD `-1.2083`
- `market_context_high->equity_24h` score `7.7223` n `85` status `ready` deltaP `32.986` edge `0.6654` maxDD `-17.009`
- `market_context_high->index_24h` score `3.1891` n `85` status `ready` deltaP `37.6756` edge `0.0551` maxDD `-1.2412`
- `news_risk_high->metal_24h` score `1.2945` n `51` status `ready` deltaP `26.2004` edge `-0.0257` maxDD `-0.2877`
- `news_risk_high->metal_4h` score `1.1595` n `74` status `ready` deltaP `21.0819` edge `-0.0007` maxDD `-0.4576`
- `market_context_high->metal_24h` score `1.0615` n `85` status `ready` deltaP `20.3181` edge `0.1001` maxDD `-3.6233`
- `news_risk_high->fx_24h` score `0.9013` n `51` status `ready` deltaP `16.0601` edge `0.016` maxDD `-0.1698`
- `news_risk_high->fx_4h` score `0.7635` n `74` status `ready` deltaP `17.5882` edge `0.0043` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6401` n `74` status `ready` deltaP `11.5593` edge `0.0021` maxDD `-0.0655`
- `news_risk_high->commodity_24h` score `0.1795` n `51` status `ready` deltaP `11.6831` edge `0.0592` maxDD `-2.1263`
- `news_risk_high->metal_1h` score `0.1741` n `74` status `ready` deltaP `7.218` edge `-0.0022` maxDD `-0.221`
- `market_context_high->metal_4h` score `0.0391` n `113` status `ready` deltaP `7.7717` edge `0.0157` maxDD `-2.3332`
- `market_context_high->index_4h` score `0.0255` n `113` status `ready` deltaP `8.5002` edge `0.0141` maxDD `-0.7333`
- `market_context_high->equity_4h` score `-0.0336` n `113` status `ready` deltaP `9.114` edge `0.115` maxDD `-8.0722`
- `market_context_high->index_1h` score `-0.071` n `125` status `ready` deltaP `9.1485` edge `0.0015` maxDD `-0.7271`
- `market_context_high->metal_1h` score `-0.079` n `125` status `ready` deltaP `7.2072` edge `0.0074` maxDD `-0.9622`
- `news_risk_high->crypto_alt_1h` score `-0.2181` n `74` status `ready` deltaP `6.1499` edge `0.0296` maxDD `-3.8849`
- `market_context_high->crypto_major_4h` score `-0.2524` n `113` status `ready` deltaP `8.8685` edge `0.0794` maxDD `-8.0977`
- `news_risk_high->index_1h` score `-0.3255` n `74` status `ready` deltaP `-1.9542` edge `-0.0015` maxDD `-0.1763`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

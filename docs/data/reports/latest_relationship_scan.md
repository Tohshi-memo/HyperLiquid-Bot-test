# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T04:22:27.813465+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11698`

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

- `news_risk_high->unknown_24h` score `932.2171` n `51` status `ready` deltaP `6.7591` edge `77.6397` maxDD `0.0`
- `news_risk_high->unknown_1h` score `17.4877` n `74` status `ready` deltaP `-3.5078` edge `1.5083` maxDD `-1.2083`
- `market_context_high->equity_24h` score `8.5477` n `79` status `ready` deltaP `36.3732` edge `0.7116` maxDD `-17.009`
- `market_context_high->index_24h` score `3.5278` n `79` status `ready` deltaP `41.3092` edge `0.0591` maxDD `-1.2412`
- `news_risk_high->metal_24h` score `1.3065` n `51` status `ready` deltaP `26.2004` edge `-0.0247` maxDD `-0.2877`
- `news_risk_high->metal_4h` score `1.0949` n `74` status `ready` deltaP `20.3197` edge `-0.001` maxDD `-0.4576`
- `market_context_high->metal_24h` score `0.9881` n `79` status `ready` deltaP `18.531` edge `0.1026` maxDD `-3.6233`
- `news_risk_high->fx_24h` score `0.8977` n `51` status `ready` deltaP `16.0601` edge `0.0157` maxDD `-0.1698`
- `news_risk_high->fx_4h` score `0.7647` n `74` status `ready` deltaP `17.5882` edge `0.0044` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6533` n `74` status `ready` deltaP `11.709` edge `0.0022` maxDD `-0.0655`
- `market_context_high->metal_4h` score `0.3712` n `113` status `ready` deltaP `11.4343` edge `0.0172` maxDD `-2.3332`
- `market_context_high->metal_1h` score `0.2452` n `125` status `ready` deltaP `11.109` edge `0.0084` maxDD `-0.9622`
- `news_risk_high->commodity_24h` score `0.2445` n `51` status `ready` deltaP `12.723` edge `0.0606` maxDD `-2.1263`
- `news_risk_high->metal_1h` score `0.1259` n `74` status `ready` deltaP `6.3198` edge `-0.0024` maxDD `-0.221`
- `market_context_high->index_1h` score `0.0328` n `125` status `ready` deltaP `11.0994` edge `0.0018` maxDD `-0.7271`
- `market_context_high->equity_4h` score `0.0279` n `113` status `ready` deltaP `9.8465` edge `0.118` maxDD `-8.0722`
- `market_context_high->index_4h` score `-0.1378` n `113` status `ready` deltaP `6.3026` edge `0.014` maxDD `-0.7333`
- `news_risk_high->crypto_alt_1h` score `-0.2633` n `74` status `ready` deltaP `5.7008` edge `0.0268` maxDD `-3.8849`
- `news_risk_high->index_1h` score `-0.3489` n `74` status `ready` deltaP `-2.4033` edge `-0.0015` maxDD `-0.1763`
- `market_context_high->crypto_major_4h` score `-0.3994` n `113` status `ready` deltaP `6.6709` edge `0.0818` maxDD `-8.0977`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

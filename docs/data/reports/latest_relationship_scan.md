# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T04:52:39.021109+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11668`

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

- `news_risk_high->unknown_24h` score `925.7059` n `51` status `ready` deltaP `6.7591` edge `77.0971` maxDD `0.0`
- `news_risk_high->unknown_1h` score `12.8834` n `74` status `ready` deltaP `-3.6575` edge `1.1256` maxDD `-1.2083`
- `market_context_high->equity_24h` score `8.5557` n `77` status `ready` deltaP `36.1431` edge `0.7138` maxDD `-17.009`
- `market_context_high->index_24h` score `3.4962` n `77` status `ready` deltaP `40.9147` edge `0.0591` maxDD `-1.2412`
- `news_risk_high->metal_24h` score `1.3065` n `51` status `ready` deltaP `26.2004` edge `-0.0247` maxDD `-0.2877`
- `news_risk_high->metal_4h` score `1.0949` n `74` status `ready` deltaP `20.3197` edge `-0.001` maxDD `-0.4576`
- `market_context_high->metal_24h` score `0.9719` n `77` status `ready` deltaP `17.8735` edge `0.1049` maxDD `-3.6233`
- `news_risk_high->fx_24h` score `0.8953` n `51` status `ready` deltaP `16.0601` edge `0.0155` maxDD `-0.1698`
- `news_risk_high->fx_4h` score `0.7647` n `74` status `ready` deltaP `17.5882` edge `0.0044` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6521` n `74` status `ready` deltaP `11.709` edge `0.0021` maxDD `-0.0655`
- `market_context_high->metal_4h` score `0.3748` n `113` status `ready` deltaP `11.4343` edge `0.0175` maxDD `-2.3332`
- `market_context_high->metal_1h` score `0.3492` n `125` status `ready` deltaP `12.4096` edge `0.0084` maxDD `-0.9622`
- `news_risk_high->commodity_24h` score `0.2656` n `51` status `ready` deltaP `13.0696` edge `0.061` maxDD `-2.1263`
- `news_risk_high->metal_1h` score `0.1095` n `74` status `ready` deltaP `6.0204` edge `-0.0025` maxDD `-0.221`
- `market_context_high->index_1h` score `0.0659` n `125` status `ready` deltaP `11.7497` edge `0.0017` maxDD `-0.7271`
- `market_context_high->equity_4h` score `0.0405` n `113` status `ready` deltaP `9.8465` edge `0.1178` maxDD `-8.0722`
- `news_risk_high->crypto_alt_1h` score `-0.2376` n `74` status `ready` deltaP `6.0002` edge `0.0281` maxDD `-3.8849`
- `market_context_high->index_4h` score `-0.2574` n `113` status `ready` deltaP `4.8376` edge `0.0138` maxDD `-0.7333`
- `news_risk_high->index_1h` score `-0.3574` n `74` status `ready` deltaP `-2.553` edge `-0.0016` maxDD `-0.1763`
- `market_context_high->crypto_major_4h` score `-0.6114` n `113` status `ready` deltaP `5.2059` edge `0.0739` maxDD `-8.0977`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

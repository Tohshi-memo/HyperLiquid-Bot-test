# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T03:52:43.187385+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11683`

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

- `news_risk_high->unknown_24h` score `935.4427` n `51` status `ready` deltaP `6.7591` edge `77.9085` maxDD `0.0`
- `news_risk_high->unknown_1h` score `19.8373` n `74` status `ready` deltaP `-3.5078` edge `1.7041` maxDD `-1.2083`
- `market_context_high->equity_24h` score `8.4452` n `81` status `ready` deltaP `36.592` edge `0.7016` maxDD `-17.009`
- `market_context_high->index_24h` score `3.5518` n `81` status `ready` deltaP `41.6843` edge `0.0586` maxDD `-1.2412`
- `news_risk_high->metal_24h` score `1.3053` n `51` status `ready` deltaP `26.2004` edge `-0.0248` maxDD `-0.2877`
- `news_risk_high->metal_4h` score `1.1083` n `74` status `ready` deltaP `20.4721` edge `-0.0009` maxDD `-0.4576`
- `market_context_high->metal_24h` score `1.0042` n `81` status `ready` deltaP `19.1561` edge `0.1005` maxDD `-3.6233`
- `news_risk_high->fx_24h` score `0.8989` n `51` status `ready` deltaP `16.0601` edge `0.0158` maxDD `-0.1698`
- `news_risk_high->fx_4h` score `0.7647` n `74` status `ready` deltaP `17.5882` edge `0.0044` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6533` n `74` status `ready` deltaP `11.709` edge `0.0022` maxDD `-0.0655`
- `news_risk_high->commodity_24h` score `0.2233` n `51` status `ready` deltaP `12.3764` edge `0.0602` maxDD `-2.1263`
- `market_context_high->metal_4h` score `0.1993` n `113` status `ready` deltaP `10.7017` edge `0.0167` maxDD `-2.3332`
- `news_risk_high->metal_1h` score `0.1414` n `74` status `ready` deltaP `6.6192` edge `-0.0024` maxDD `-0.221`
- `market_context_high->metal_1h` score `0.1375` n `125` status `ready` deltaP `9.8084` edge `0.0081` maxDD `-0.9622`
- `market_context_high->equity_4h` score `0.0224` n `113` status `ready` deltaP `9.8465` edge `0.1173` maxDD `-8.0722`
- `market_context_high->index_4h` score `-0.0126` n `113` status `ready` deltaP `7.7676` edge `0.0141` maxDD `-0.7333`
- `market_context_high->index_1h` score `-0.0356` n `125` status `ready` deltaP `9.7988` edge `0.0017` maxDD `-0.7271`
- `news_risk_high->crypto_alt_1h` score `-0.2656` n `74` status `ready` deltaP `5.7008` edge `0.0265` maxDD `-3.8849`
- `market_context_high->crypto_major_4h` score `-0.3048` n `113` status `ready` deltaP `7.4034` edge `0.0848` maxDD `-8.0977`
- `news_risk_high->index_1h` score `-0.3333` n `74` status `ready` deltaP `-2.1039` edge `-0.0015` maxDD `-0.1763`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

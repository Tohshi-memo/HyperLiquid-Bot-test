# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T04:07:41.214236+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11686`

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

- `news_risk_high->unknown_24h` score `935.4655` n `51` status `ready` deltaP `6.7591` edge `77.9104` maxDD `0.0`
- `news_risk_high->unknown_1h` score `19.8481` n `74` status `ready` deltaP `-3.5078` edge `1.705` maxDD `-1.2083`
- `market_context_high->equity_24h` score `8.5134` n `80` status `ready` deltaP `36.484` edge `0.708` maxDD `-17.009`
- `market_context_high->index_24h` score `3.5405` n `80` status `ready` deltaP `41.4991` edge `0.0589` maxDD `-1.2412`
- `news_risk_high->metal_24h` score `1.3053` n `51` status `ready` deltaP `26.2004` edge `-0.0248` maxDD `-0.2877`
- `news_risk_high->metal_4h` score `1.0949` n `74` status `ready` deltaP `20.3197` edge `-0.001` maxDD `-0.4576`
- `market_context_high->metal_24h` score `0.996` n `80` status `ready` deltaP `18.8475` edge `0.1015` maxDD `-3.6233`
- `news_risk_high->fx_24h` score `0.8989` n `51` status `ready` deltaP `16.0601` edge `0.0158` maxDD `-0.1698`
- `news_risk_high->fx_4h` score `0.7647` n `74` status `ready` deltaP `17.5882` edge `0.0044` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6533` n `74` status `ready` deltaP `11.709` edge `0.0022` maxDD `-0.0655`
- `market_context_high->metal_4h` score `0.37` n `113` status `ready` deltaP `11.4343` edge `0.0171` maxDD `-2.3332`
- `news_risk_high->commodity_24h` score `0.2347` n `51` status `ready` deltaP `12.5497` edge `0.0605` maxDD `-2.1263`
- `market_context_high->metal_1h` score `0.192` n `125` status `ready` deltaP `10.4587` edge `0.0083` maxDD `-0.9622`
- `news_risk_high->metal_1h` score `0.1336` n `74` status `ready` deltaP `6.4695` edge `-0.0024` maxDD `-0.221`
- `market_context_high->equity_4h` score `0.0255` n `113` status `ready` deltaP `9.8465` edge `0.1177` maxDD `-8.0722`
- `market_context_high->index_1h` score `-0.0018` n `125` status `ready` deltaP `10.4491` edge `0.0017` maxDD `-0.7271`
- `market_context_high->index_4h` score `-0.078` n `113` status `ready` deltaP `7.0351` edge `0.0141` maxDD `-0.7333`
- `news_risk_high->crypto_alt_1h` score `-0.2656` n `74` status `ready` deltaP `5.7008` edge `0.0265` maxDD `-3.8849`
- `market_context_high->crypto_major_4h` score `-0.306` n `113` status `ready` deltaP `7.4034` edge `0.0847` maxDD `-8.0977`
- `news_risk_high->index_1h` score `-0.3411` n `74` status `ready` deltaP `-2.2536` edge `-0.0015` maxDD `-0.1763`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

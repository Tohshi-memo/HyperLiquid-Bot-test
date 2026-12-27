# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T03:22:34.330511+00:00`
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

- `news_risk_high->unknown_24h` score `937.4953` n `51` status `ready` deltaP `6.5858` edge `78.0807` maxDD `0.0`
- `news_risk_high->unknown_1h` score `19.8013` n `74` status `ready` deltaP `-3.5078` edge `1.7011` maxDD `-1.2083`
- `market_context_high->equity_24h` score `8.1156` n `83` status `ready` deltaP `34.7372` edge `0.6865` maxDD `-17.009`
- `market_context_high->index_24h` score `3.3707` n `83` status `ready` deltaP `39.6316` edge `0.0572` maxDD `-1.2412`
- `news_risk_high->metal_24h` score `1.3017` n `51` status `ready` deltaP `26.2004` edge `-0.0251` maxDD `-0.2877`
- `news_risk_high->metal_4h` score `1.1339` n `74` status `ready` deltaP `20.777` edge `-0.0008` maxDD `-0.4576`
- `market_context_high->metal_24h` score `1.0258` n `83` status `ready` deltaP `19.7511` edge `0.0993` maxDD `-3.6233`
- `news_risk_high->fx_24h` score `0.9013` n `51` status `ready` deltaP `16.0601` edge `0.016` maxDD `-0.1698`
- `news_risk_high->fx_4h` score `0.7647` n `74` status `ready` deltaP `17.5882` edge `0.0044` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6413` n `74` status `ready` deltaP `11.5593` edge `0.0022` maxDD `-0.0655`
- `news_risk_high->commodity_24h` score `0.1998` n `51` status `ready` deltaP `12.0297` edge `0.0595` maxDD `-2.1263`
- `news_risk_high->metal_1h` score `0.1578` n `74` status `ready` deltaP `6.9186` edge `-0.0023` maxDD `-0.221`
- `market_context_high->metal_4h` score `0.1192` n `113` status `ready` deltaP `9.2367` edge `0.0162` maxDD `-2.3332`
- `market_context_high->metal_1h` score `0.0287` n `125` status `ready` deltaP `8.5078` edge `0.0077` maxDD `-0.9622`
- `market_context_high->index_4h` score `0.0255` n `113` status `ready` deltaP `8.5002` edge `0.0141` maxDD `-0.7333`
- `market_context_high->equity_4h` score `-0.0211` n `113` status `ready` deltaP `9.114` edge `0.1166` maxDD `-8.0722`
- `market_context_high->index_1h` score `-0.0702` n `125` status `ready` deltaP `9.1485` edge `0.0016` maxDD `-0.7271`
- `market_context_high->crypto_major_4h` score `-0.16` n `113` status `ready` deltaP `8.8685` edge `0.0871` maxDD `-8.0977`
- `news_risk_high->crypto_alt_1h` score `-0.2384` n `74` status `ready` deltaP `6.0002` edge `0.028` maxDD `-3.8849`
- `news_risk_high->index_1h` score `-0.3255` n `74` status `ready` deltaP `-1.9542` edge `-0.0015` maxDD `-0.1763`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

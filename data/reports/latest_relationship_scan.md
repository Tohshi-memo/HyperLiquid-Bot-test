# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T18:07:49.569282+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `13002`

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

- `news_risk_high->unknown_24h` score `894.5667` n `74` status `ready` deltaP `5.2083` edge `74.5125` maxDD `0.0`
- `market_context_high->unknown_4h` score `45.538` n `141` status `ready` deltaP `5.0499` edge `3.7701` maxDD `-0.3812`
- `market_context_high->crypto_alt_24h` score `7.6149` n `63` status `ready` deltaP `24.008` edge `0.7126` maxDD `-16.0462`
- `market_context_high->equity_24h` score `7.0102` n `63` status `ready` deltaP `33.1597` edge `0.6049` maxDD `-17.009`
- `market_context_high->crypto_major_24h` score `5.9772` n `63` status `ready` deltaP `16.2947` edge `0.549` maxDD `-9.7624`
- `market_context_high->index_24h` score `3.0281` n `63` status `ready` deltaP `37.0288` edge `0.046` maxDD `-1.2412`
- `market_context_high->equity_4h` score `1.7174` n `141` status `ready` deltaP `18.7684` edge `0.1263` maxDD `-5.9976`
- `market_context_high->metal_24h` score `1.6682` n `63` status `ready` deltaP `17.2123` edge `0.1183` maxDD `-3.1889`
- `news_risk_high->metal_24h` score `1.2856` n `74` status `ready` deltaP `25.685` edge `-0.023` maxDD `-0.2877`
- `news_risk_high->fx_4h` score `0.9792` n `74` status `ready` deltaP `20.1796` edge `0.005` maxDD `-0.3012`
- `news_risk_high->metal_4h` score `0.9476` n `74` status `ready` deltaP `18.6429` edge `-0.0021` maxDD `-0.4576`
- `market_context_high->metal_4h` score `0.8035` n `141` status `ready` deltaP `16.7932` edge `0.0175` maxDD `-2.3332`
- `news_risk_high->fx_1h` score `0.7359` n `74` status `ready` deltaP `12.7569` edge `0.0021` maxDD `-0.0655`
- `market_context_high->index_4h` score `0.6395` n `141` status `ready` deltaP `12.9086` edge `0.0139` maxDD `-0.7333`
- `market_context_high->metal_1h` score `0.5281` n `153` status `ready` deltaP `14.7499` edge `0.0077` maxDD `-0.9622`
- `news_risk_high->metal_1h` score `0.0535` n `74` status `ready` deltaP `4.9725` edge `-0.0027` maxDD `-0.221`
- `market_context_high->index_1h` score `0.0265` n `153` status `ready` deltaP `10.7843` edge `0.0019` maxDD `-0.7271`
- `market_context_high->crypto_alt_4h` score `-0.0481` n `141` status `ready` deltaP `6.5386` edge `0.0804` maxDD `-6.2396`
- `market_context_high->fx_24h` score `-0.3183` n `63` status `ready` deltaP `3.9931` edge `0.004` maxDD `-1.0474`
- `news_risk_high->index_1h` score `-0.3652` n `74` status `ready` deltaP `-2.7027` edge `-0.0016` maxDD `-0.1763`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

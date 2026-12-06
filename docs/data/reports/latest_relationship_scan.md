# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T06:52:27.087720+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `4379`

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

- `market_context_high->unknown_4h` score `975.1403` n `51` status `ready` deltaP `3.6585` edge `81.2373` maxDD `0.0`
- `market_context_high->unknown_1h` score `229.6682` n `51` status `ready` deltaP `3.8628` edge `19.1219` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `68.9675` n `51` status `ready` deltaP `71.3542` edge `5.2716` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `59.076` n `51` status `ready` deltaP `66.8403` edge `4.4774` maxDD `0.0`
- `market_context_high->equity_24h` score `28.9926` n `51` status `ready` deltaP `39.7569` edge `2.151` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `23.4764` n `51` status `ready` deltaP `48.1229` edge `1.6942` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `18.5356` n `51` status `ready` deltaP `42.9191` edge `1.3163` maxDD `-3.2901`
- `news_risk_high->crypto_major_4h` score `17.0954` n `48` status `ready` deltaP `39.1768` edge `1.2271` maxDD `-3.4262`
- `news_risk_high->crypto_alt_4h` score `13.0355` n `48` status `ready` deltaP `34.0955` edge `0.9108` maxDD `-1.8116`
- `market_context_high->equity_4h` score `7.8593` n `51` status `ready` deltaP `34.8607` edge `0.4504` maxDD `-1.229`
- `market_context_high->index_24h` score `6.6214` n `51` status `ready` deltaP `44.0972` edge `0.2578` maxDD `0.0`
- `market_context_high->commodity_24h` score `6.0413` n `51` status `ready` deltaP `39.4914` edge `0.6036` maxDD `-3.3879`
- `news_risk_high->commodity_4h` score `3.5756` n `48` status `ready` deltaP `42.378` edge `0.0397` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `3.0093` n `48` status `ready` deltaP `36.2805` edge `0.0272` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.8831` n `54` status `ready` deltaP `11.2442` edge `0.2937` maxDD `-8.2723`
- `market_context_high->index_4h` score `2.0395` n `51` status `ready` deltaP `20.5255` edge `0.0608` maxDD `-0.214`
- `market_context_high->crypto_major_1h` score `1.881` n `51` status `ready` deltaP `10.5906` edge `0.2909` maxDD `-6.9613`
- `news_risk_high->crypto_alt_1h` score `1.6293` n `54` status `ready` deltaP `5.8938` edge `0.1928` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.4612` n `48` status `ready` deltaP `22.2053` edge `0.0087` maxDD `-0.1305`
- `market_context_high->crypto_alt_1h` score `1.4122` n `51` status `ready` deltaP `6.9831` edge `0.231` maxDD `-5.387`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

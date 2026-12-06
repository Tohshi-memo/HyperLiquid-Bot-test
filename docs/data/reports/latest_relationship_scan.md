# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T06:22:22.724397+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `4377`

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

- `market_context_high->unknown_4h` score `971.1767` n `51` status `ready` deltaP `3.6585` edge `80.907` maxDD `0.0`
- `market_context_high->unknown_1h` score `229.9838` n `51` status `ready` deltaP `3.8628` edge `19.1482` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `68.8414` n `51` status `ready` deltaP `71.0069` edge `5.2634` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `58.9834` n `51` status `ready` deltaP `66.4931` edge `4.472` maxDD `0.0`
- `market_context_high->equity_24h` score `28.8652` n `51` status `ready` deltaP `39.4097` edge `2.1427` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `23.5716` n `51` status `ready` deltaP `48.4278` edge `1.7001` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `18.5836` n `51` status `ready` deltaP `42.9191` edge `1.3203` maxDD `-3.2901`
- `news_risk_high->crypto_major_4h` score `15.3486` n `48` status `ready` deltaP `35.315` edge `1.1533` maxDD `-7.1079`
- `news_risk_high->crypto_alt_4h` score `12.1606` n `48` status `ready` deltaP `34.0955` edge `0.8601` maxDD `-4.2549`
- `market_context_high->equity_4h` score `7.9113` n `51` status `ready` deltaP `35.1656` edge `0.4527` maxDD `-1.229`
- `market_context_high->index_24h` score `6.5768` n `51` status `ready` deltaP `43.75` edge `0.2564` maxDD `0.0`
- `market_context_high->commodity_24h` score `6.0382` n `51` status `ready` deltaP `39.4914` edge `0.6032` maxDD `-3.3879`
- `news_risk_high->commodity_4h` score `3.2378` n `48` status `ready` deltaP `38.5162` edge `0.0373` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `3.0093` n `48` status `ready` deltaP `36.2805` edge `0.0272` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.764` n `56` status `ready` deltaP `10.896` edge `0.2861` maxDD `-8.2723`
- `market_context_high->index_4h` score `2.0675` n `51` status `ready` deltaP `20.8304` edge `0.0611` maxDD `-0.214`
- `market_context_high->crypto_major_1h` score `1.8701` n `51` status `ready` deltaP `10.4409` edge `0.2905` maxDD `-6.9613`
- `market_context_high->crypto_alt_1h` score `1.4239` n `51` status `ready` deltaP `7.1328` edge `0.2315` maxDD `-5.387`
- `news_risk_high->crypto_alt_1h` score `1.4019` n `56` status `ready` deltaP `4.1916` edge `0.1852` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.0466` n `48` status `ready` deltaP `18.3435` edge `0.0029` maxDD `-0.3713`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

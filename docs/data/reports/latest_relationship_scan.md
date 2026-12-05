# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T23:53:02.258786+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `4227`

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

- `market_context_high->unknown_4h` score `988.8395` n `51` status `ready` deltaP `3.6585` edge `82.3789` maxDD `0.0`
- `market_context_high->unknown_1h` score `226.235` n `51` status `ready` deltaP `3.7131` edge `18.8368` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `67.8623` n `51` status `ready` deltaP `68.9236` edge `5.1957` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `59.0902` n `51` status `ready` deltaP `65.2778` edge `4.489` maxDD `0.0`
- `market_context_high->equity_24h` score `27.9736` n `51` status `ready` deltaP `38.1944` edge `2.0765` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `24.5411` n `51` status `ready` deltaP `50.2571` edge `1.7687` maxDD `-3.3591`
- `news_risk_high->unknown_1h` score `22.1816` n `44` status `ready` deltaP `-3.7289` edge `1.8887` maxDD `-0.5632`
- `market_context_high->crypto_alt_4h` score `19.3311` n `51` status `ready` deltaP `45.663` edge `1.3643` maxDD `-3.2901`
- `market_context_high->equity_4h` score `7.9281` n `51` status `ready` deltaP `35.1656` edge `0.4541` maxDD `-1.229`
- `market_context_high->commodity_24h` score `6.1612` n `51` status `ready` deltaP `41.2275` edge `0.6074` maxDD `-3.3879`
- `market_context_high->index_24h` score `6.0688` n `51` status `ready` deltaP `39.4097` edge `0.243` maxDD `0.0`
- `news_risk_high->fx_4h` score `3.1721` n `32` status `ready` deltaP `36.5854` edge `0.0304` maxDD `-0.1304`
- `market_context_high->crypto_major_1h` score `2.012` n `51` status `ready` deltaP `11.0397` edge `0.3047` maxDD `-6.9613`
- `market_context_high->index_4h` score `1.9704` n `51` status `ready` deltaP `19.9157` edge `0.0591` maxDD `-0.214`
- `news_risk_high->crypto_alt_4h` score `1.9159` n `32` status `ready` deltaP `12.8811` edge `0.3998` maxDD `-14.8704`
- `market_context_high->crypto_alt_1h` score `1.5057` n `51` status `ready` deltaP `7.7316` edge `0.238` maxDD `-5.387`
- `market_context_high->commodity_4h` score `0.4909` n `51` status `ready` deltaP `6.0527` edge `0.0768` maxDD `-1.0997`
- `market_context_high->fx_1h` score `0.312` n `51` status `ready` deltaP `8.031` edge `0.0008` maxDD `-0.2674`
- `news_risk_high->metal_1h` score `-0.0603` n `44` status `ready` deltaP `3.797` edge `-0.0018` maxDD `-0.1665`
- `news_risk_high->crypto_major_1h` score `-0.0654` n `44` status `ready` deltaP `1.5922` edge `0.1094` maxDD `-8.2723`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

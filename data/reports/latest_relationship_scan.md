# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T20:22:27.676196+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `3965`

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

- `market_context_high->unknown_4h` score `985.4939` n `51` status `ready` deltaP `3.6585` edge `82.1001` maxDD `0.0`
- `market_context_high->unknown_1h` score `240.3579` n `51` status `ready` deltaP `3.264` edge `20.0167` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `65.8881` n `51` status `ready` deltaP `67.3611` edge `5.0416` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `57.8487` n `51` status `ready` deltaP `65.1042` edge `4.3867` maxDD `0.0`
- `market_context_high->equity_24h` score `27.3638` n `51` status `ready` deltaP `36.6319` edge `2.0361` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `24.8237` n `51` status `ready` deltaP `51.629` edge `1.7831` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `19.7893` n `51` status `ready` deltaP `47.3398` edge `1.3913` maxDD `-3.2901`
- `market_context_high->equity_4h` score `7.7667` n `51` status `ready` deltaP `33.7937` edge `0.4498` maxDD `-1.229`
- `market_context_high->commodity_24h` score `6.1753` n `51` status `ready` deltaP `41.2275` edge `0.6092` maxDD `-3.3879`
- `market_context_high->index_24h` score `5.8222` n `51` status `ready` deltaP `37.1528` edge `0.2375` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `2.0097` n `51` status `ready` deltaP `11.0397` edge `0.3044` maxDD `-6.9613`
- `market_context_high->index_4h` score `1.8218` n `51` status `ready` deltaP `18.2389` edge `0.0579` maxDD `-0.214`
- `market_context_high->crypto_alt_1h` score `1.5439` n `51` status `ready` deltaP `7.7316` edge `0.2429` maxDD `-5.387`
- `market_context_high->commodity_4h` score `0.6102` n `51` status `ready` deltaP `7.4247` edge `0.0776` maxDD `-1.0997`
- `news_risk_high->crypto_major_1h` score `0.5812` n `32` status `ready` deltaP `3.0127` edge `0.1501` maxDD `-7.7401`
- `market_context_high->fx_1h` score `0.3275` n `51` status `ready` deltaP `8.1807` edge `0.0011` maxDD `-0.2674`
- `news_risk_high->metal_1h` score `0.2252` n `32` status `ready` deltaP `8.0277` edge `0.0018` maxDD `-0.116`
- `market_context_high->fx_4h` score `-0.2974` n `51` status `ready` deltaP `8.429` edge `-0.0106` maxDD `-1.2965`
- `market_context_high->commodity_1h` score `-0.4703` n `51` status `ready` deltaP `0.2025` edge `-0.0055` maxDD `-1.1581`
- `news_risk_high->commodity_1h` score `-0.4929` n `32` status `ready` deltaP `-6.2313` edge `0.0011` maxDD `-0.1532`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

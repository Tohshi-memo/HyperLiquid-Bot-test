# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T23:37:24.104026+00:00`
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

- `market_context_high->unknown_4h` score `985.1795` n `51` status `ready` deltaP `3.6585` edge `82.0739` maxDD `0.0`
- `market_context_high->unknown_1h` score `222.6122` n `51` status `ready` deltaP `3.5634` edge `18.5359` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `67.768` n `51` status `ready` deltaP `68.75` edge `5.189` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `59.107` n `51` status `ready` deltaP `65.2778` edge `4.4904` maxDD `0.0`
- `news_risk_high->unknown_1h` score `32.1056` n `43` status `ready` deltaP `-1.8173` edge `2.6987` maxDD `-0.556`
- `market_context_high->equity_24h` score `27.9496` n `51` status `ready` deltaP `38.1944` edge `2.0745` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `24.5725` n `51` status `ready` deltaP `50.4095` edge `1.7703` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `19.3853` n `51` status `ready` deltaP `45.8154` edge `1.3678` maxDD `-3.2901`
- `market_context_high->equity_4h` score `7.9221` n `51` status `ready` deltaP `35.1656` edge `0.4536` maxDD `-1.229`
- `market_context_high->commodity_24h` score `6.1643` n `51` status `ready` deltaP `41.2275` edge `0.6078` maxDD `-3.3879`
- `market_context_high->index_24h` score `6.0501` n `51` status `ready` deltaP `39.2361` edge `0.2426` maxDD `0.0`
- `news_risk_high->fx_4h` score `3.1733` n `32` status `ready` deltaP `36.5854` edge `0.0305` maxDD `-0.1304`
- `market_context_high->crypto_major_1h` score `2.0136` n `51` status `ready` deltaP `11.0397` edge `0.3049` maxDD `-6.9613`
- `market_context_high->index_4h` score `1.9558` n `51` status `ready` deltaP `19.7633` edge `0.0589` maxDD `-0.214`
- `news_risk_high->crypto_alt_4h` score `1.9511` n `32` status `ready` deltaP `13.0335` edge `0.4033` maxDD `-14.8704`
- `market_context_high->crypto_alt_1h` score `1.5205` n `51` status `ready` deltaP `7.8813` edge `0.2389` maxDD `-5.387`
- `market_context_high->commodity_4h` score `0.5055` n `51` status `ready` deltaP `6.2051` edge `0.077` maxDD `-1.0997`
- `market_context_high->fx_1h` score `0.3239` n `51` status `ready` deltaP `8.1807` edge `0.0008` maxDD `-0.2674`
- `news_risk_high->crypto_major_1h` score `0.0485` n `43` status `ready` deltaP `2.6493` edge `0.1144` maxDD `-8.0677`
- `news_risk_high->metal_1h` score `0.043` n `43` status `ready` deltaP `5.0655` edge `-0.0014` maxDD `-0.1485`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T22:52:25.260654+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `3999`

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

- `market_context_high->unknown_4h` score `978.1103` n `51` status `ready` deltaP `3.6585` edge `81.4848` maxDD `0.0`
- `market_context_high->unknown_1h` score `215.3907` n `51` status `ready` deltaP `3.4137` edge `17.9351` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `67.69` n `51` status `ready` deltaP `68.75` edge `5.1825` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `59.2951` n `51` status `ready` deltaP `65.7986` edge `4.5026` maxDD `0.0`
- `market_context_high->equity_24h` score `27.9064` n `51` status `ready` deltaP `38.1944` edge `2.0709` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `24.6331` n `51` status `ready` deltaP `50.8668` edge `1.7723` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `19.4939` n `51` status `ready` deltaP `46.2728` edge `1.3738` maxDD `-3.2901`
- `news_risk_high->unknown_1h` score `18.325` n `40` status `ready` deltaP `-0.1647` edge `1.5393` maxDD `-0.556`
- `market_context_high->equity_4h` score `7.8579` n `51` status `ready` deltaP `34.7083` edge `0.4513` maxDD `-1.229`
- `market_context_high->commodity_24h` score `6.1827` n `51` status `ready` deltaP `41.4012` edge `0.609` maxDD `-3.3879`
- `market_context_high->index_24h` score `6.0139` n `51` status `ready` deltaP `38.8889` edge `0.2419` maxDD `0.0`
- `news_risk_high->fx_4h` score `3.1299` n `31` status `ready` deltaP `36.133` edge `0.0299` maxDD `-0.1304`
- `market_context_high->crypto_major_1h` score `1.9761` n `51` status `ready` deltaP `11.0397` edge `0.3001` maxDD `-6.9613`
- `market_context_high->index_4h` score `1.9132` n `51` status `ready` deltaP `19.306` edge `0.0584` maxDD `-0.214`
- `news_risk_high->crypto_alt_4h` score `1.679` n `31` status `ready` deltaP `12.1804` edge `0.3741` maxDD `-14.8704`
- `market_context_high->crypto_alt_1h` score `1.4886` n `51` status `ready` deltaP `7.7316` edge `0.2358` maxDD `-5.387`
- `news_risk_high->crypto_major_1h` score `1.0098` n `40` status `ready` deltaP `6.1377` edge `0.2103` maxDD `-7.7401`
- `market_context_high->commodity_4h` score `0.548` n `51` status `ready` deltaP `6.6625` edge `0.0775` maxDD `-1.0997`
- `news_risk_high->metal_1h` score `0.4204` n `40` status `ready` deltaP `8.9521` edge `0.0018` maxDD `-0.116`
- `market_context_high->fx_1h` score `0.3251` n `51` status `ready` deltaP `8.1807` edge `0.0009` maxDD `-0.2674`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

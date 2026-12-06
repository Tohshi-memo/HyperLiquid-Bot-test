# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T02:52:25.782754+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `4285`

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

- `market_context_high->unknown_4h` score `968.1455` n `51` status `ready` deltaP `3.6585` edge `80.6544` maxDD `0.0`
- `market_context_high->unknown_1h` score `227.459` n `51` status `ready` deltaP `3.7131` edge `18.9388` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `68.296` n `51` status `ready` deltaP `69.9653` edge `5.2249` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `58.6575` n `51` status `ready` deltaP `65.1042` edge `4.4541` maxDD `0.0`
- `market_context_high->equity_24h` score `28.216` n `51` status `ready` deltaP `38.1944` edge `2.0967` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `24.3797` n `51` status `ready` deltaP `49.7998` edge `1.7583` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `19.027` n `51` status `ready` deltaP `44.291` edge `1.3481` maxDD `-3.2901`
- `market_context_high->equity_4h` score `8.1071` n `51` status `ready` deltaP `36.2327` edge `0.4619` maxDD `-1.229`
- `market_context_high->index_24h` score `6.2828` n `51` status `ready` deltaP `41.3194` edge `0.2481` maxDD `0.0`
- `market_context_high->commodity_24h` score `6.0304` n `51` status `ready` deltaP `39.4914` edge `0.6022` maxDD `-3.3879`
- `news_risk_high->crypto_alt_4h` score `3.9224` n `43` status `ready` deltaP `24.2271` edge `0.5764` maxDD `-14.8033`
- `news_risk_high->fx_4h` score `2.8521` n `43` status `ready` deltaP `34.4052` edge `0.0266` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.5902` n `55` status `ready` deltaP `11.7528` edge `0.2659` maxDD `-8.2723`
- `market_context_high->index_4h` score `2.1491` n `51` status `ready` deltaP `21.745` edge `0.0618` maxDD `-0.214`
- `market_context_high->crypto_major_1h` score `1.8639` n `51` status `ready` deltaP `10.2912` edge `0.2907` maxDD `-6.9613`
- `news_risk_high->crypto_major_4h` score `1.6211` n `43` status `ready` deltaP `13.0921` edge `0.3911` maxDD `-17.6435`
- `market_context_high->crypto_alt_1h` score `1.4317` n `51` status `ready` deltaP `7.2825` edge `0.2315` maxDD `-5.387`
- `news_risk_high->crypto_alt_1h` score `0.7338` n `55` status `ready` deltaP `-0.2042` edge `0.1755` maxDD `-6.039`
- `news_risk_high->commodity_4h` score `0.5693` n `43` status `ready` deltaP `17.7822` edge `0.013` maxDD `-0.6844`
- `market_context_high->commodity_4h` score `0.3387` n `51` status `ready` deltaP `4.3759` edge `0.0753` maxDD `-1.0997`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

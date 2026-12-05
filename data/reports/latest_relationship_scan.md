# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T22:22:33.129529+00:00`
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

- `market_context_high->unknown_4h` score `979.7735` n `51` status `ready` deltaP `3.6585` edge `81.6234` maxDD `0.0`
- `market_context_high->unknown_1h` score `227.1399` n `51` status `ready` deltaP `3.4137` edge `18.9142` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `67.498` n `51` status `ready` deltaP `68.75` edge `5.1665` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `59.1967` n `51` status `ready` deltaP `65.7986` edge `4.4944` maxDD `0.0`
- `market_context_high->equity_24h` score `27.8529` n `51` status `ready` deltaP `38.0208` edge `2.0676` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `24.6911` n `51` status `ready` deltaP `51.1717` edge `1.7751` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `19.5879` n `51` status `ready` deltaP `46.5776` edge `1.3796` maxDD `-3.2901`
- `market_context_high->equity_4h` score `7.8251` n `51` status `ready` deltaP `34.4034` edge `0.4506` maxDD `-1.229`
- `market_context_high->commodity_24h` score `6.1949` n `51` status `ready` deltaP `41.5748` edge `0.6094` maxDD `-3.3879`
- `market_context_high->index_24h` score `5.9801` n `51` status `ready` deltaP `38.5417` edge `0.2414` maxDD `0.0`
- `news_risk_high->crypto_major_1h` score `2.2814` n `38` status `ready` deltaP `8.4699` edge `0.2554` maxDD `-7.7401`
- `market_context_high->crypto_major_1h` score `1.941` n `51` status `ready` deltaP `10.7403` edge `0.2976` maxDD `-6.9613`
- `market_context_high->index_4h` score `1.8876` n `51` status `ready` deltaP `19.0011` edge `0.0583` maxDD `-0.214`
- `market_context_high->crypto_alt_1h` score `1.4621` n `51` status `ready` deltaP `7.4322` edge `0.2344` maxDD `-5.387`
- `news_risk_high->metal_1h` score `0.6598` n `38` status `ready` deltaP `11.8106` edge `0.0027` maxDD `-0.116`
- `market_context_high->commodity_4h` score `0.576` n `51` status `ready` deltaP `6.9673` edge `0.0778` maxDD `-1.0997`
- `news_risk_high->crypto_alt_1h` score `0.4978` n `38` status `ready` deltaP `-3.4037` edge `0.1995` maxDD `-6.039`
- `market_context_high->fx_1h` score `0.3` n `51` status `ready` deltaP `7.8813` edge `0.0008` maxDD `-0.2674`
- `news_risk_high->commodity_1h` score `0.0457` n `38` status `ready` deltaP `3.1437` edge `0.0056` maxDD `-0.1532`
- `news_risk_high->fx_1h` score `-0.2388` n `38` status `ready` deltaP `-0.3231` edge `0.0081` maxDD `-0.0676`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

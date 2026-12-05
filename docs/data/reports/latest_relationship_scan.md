# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T11:22:29.851823+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `3941`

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

- `market_context_high->unknown_4h` score `568.8537` n `69` status `ready` deltaP `2.3617` edge `47.3954` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `48.8189` n `69` status `ready` deltaP `52.1815` edge `3.8128` maxDD `-5.0615`
- `market_context_high->crypto_alt_24h` score `36.0587` n `69` status `ready` deltaP `45.6899` edge `2.9661` maxDD `-17.5977`
- `market_context_high->equity_24h` score `20.4222` n `69` status `ready` deltaP `30.3819` edge `1.4993` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `19.4731` n `69` status `ready` deltaP `44.0416` edge `1.3878` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `11.3823` n `69` status `ready` deltaP `30.0106` edge `0.965` maxDD `-12.9902`
- `market_context_high->commodity_24h` score `7.8499` n `69` status `ready` deltaP `41.1156` edge `0.4724` maxDD `-3.3879`
- `market_context_high->equity_4h` score `4.8775` n `69` status `ready` deltaP `22.9277` edge `0.3023` maxDD `-1.229`
- `market_context_high->index_24h` score `4.6994` n `69` status `ready` deltaP `30.9028` edge `0.1856` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `1.4166` n `69` status `ready` deltaP `9.1621` edge `0.2449` maxDD `-7.2824`
- `market_context_high->index_4h` score `0.8346` n `69` status `ready` deltaP `10.114` edge `0.0423` maxDD `-0.214`
- `market_context_high->crypto_alt_1h` score `0.6343` n `69` status `ready` deltaP `3.2153` edge `0.1818` maxDD `-7.0867`
- `market_context_high->fx_1h` score `0.5326` n `69` status `ready` deltaP `10.7133` edge `0.0013` maxDD `-0.2674`
- `market_context_high->commodity_4h` score `0.2444` n `69` status `ready` deltaP `3.6165` edge `0.0725` maxDD `-1.0997`
- `market_context_high->fx_4h` score `0.0368` n `69` status `ready` deltaP `11.8571` edge `-0.0038` maxDD `-1.3089`
- `market_context_high->commodity_1h` score `0.0274` n `69` status `ready` deltaP `8.4678` edge `0.0032` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.1796` n `69` status `ready` deltaP `2.7792` edge `0.0035` maxDD `-0.2714`
- `market_context_high->equity_1h` score `-0.6691` n `69` status `ready` deltaP `-1.766` edge `0.0099` maxDD `-3.0464`
- `market_context_high->fx_24h` score `-0.9636` n `69` status `ready` deltaP `10.6808` edge `0.0282` maxDD `-5.0429`
- `market_context_high->metal_4h` score `-2.004` n `69` status `ready` deltaP `-20.2479` edge `-0.0454` maxDD `-2.1226`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

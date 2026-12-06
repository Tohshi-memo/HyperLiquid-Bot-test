# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T04:37:29.941977+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `4335`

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

- `market_context_high->unknown_4h` score `967.5479` n `51` status `ready` deltaP `3.6585` edge `80.6046` maxDD `0.0`
- `market_context_high->unknown_1h` score `231.1034` n `51` status `ready` deltaP `3.7131` edge `19.2425` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `68.4196` n `51` status `ready` deltaP `69.9653` edge `5.2352` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `58.6582` n `51` status `ready` deltaP `65.2778` edge `4.453` maxDD `0.0`
- `market_context_high->equity_24h` score `28.477` n `51` status `ready` deltaP `38.3681` edge `2.1173` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `23.9749` n `51` status `ready` deltaP `49.4949` edge `1.7266` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `18.746` n `51` status `ready` deltaP `43.224` edge `1.3318` maxDD `-3.2901`
- `market_context_high->equity_4h` score `8.0395` n `51` status `ready` deltaP `35.9278` edge `0.4583` maxDD `-1.229`
- `market_context_high->index_24h` score `6.4268` n `51` status `ready` deltaP `42.5347` edge `0.252` maxDD `0.0`
- `market_context_high->commodity_24h` score `6.032` n `51` status `ready` deltaP `39.4914` edge `0.6024` maxDD `-3.3879`
- `news_risk_high->crypto_major_4h` score `5.6131` n `48` status `ready` deltaP `21.7988` edge `0.817` maxDD `-16.0822`
- `news_risk_high->crypto_alt_4h` score `5.5816` n `48` status `ready` deltaP `30.2338` edge `0.7141` maxDD `-12.6717`
- `news_risk_high->crypto_major_1h` score `2.9817` n `60` status `ready` deltaP `11.7565` edge `0.2985` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.8428` n `48` status `ready` deltaP `34.3496` edge `0.0262` maxDD `-0.1304`
- `market_context_high->index_4h` score `2.1601` n `51` status `ready` deltaP `21.8974` edge `0.0617` maxDD `-0.214`
- `market_context_high->crypto_major_1h` score `1.8054` n `51` status `ready` deltaP `9.9918` edge `0.2852` maxDD `-6.9613`
- `market_context_high->crypto_alt_1h` score `1.4075` n `51` status `ready` deltaP `6.9831` edge `0.2304` maxDD `-5.387`
- `news_risk_high->commodity_4h` score `1.0932` n `48` status `ready` deltaP `25.0` edge `0.0224` maxDD `-0.5799`
- `news_risk_high->crypto_alt_1h` score `0.5877` n `60` status `ready` deltaP `2.3752` edge `0.1725` maxDD `-6.039`
- `news_risk_high->commodity_1h` score `0.4103` n `60` status `ready` deltaP `10.7285` edge `0.008` maxDD `-0.1532`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

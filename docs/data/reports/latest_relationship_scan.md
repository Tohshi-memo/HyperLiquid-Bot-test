# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T00:52:26.168200+00:00`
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

- `market_context_high->unknown_4h` score `990.3239` n `51` status `ready` deltaP `3.6585` edge `82.5026` maxDD `0.0`
- `market_context_high->unknown_1h` score `228.947` n `51` status `ready` deltaP `3.7131` edge `19.0628` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `68.1854` n `51` status `ready` deltaP `69.6181` edge `5.218` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `59.0122` n `51` status `ready` deltaP `65.2778` edge `4.4825` maxDD `0.0`
- `market_context_high->equity_24h` score `28.0792` n `51` status `ready` deltaP `38.1944` edge `2.0853` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `24.4601` n `51` status `ready` deltaP `49.7998` edge `1.765` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `19.1913` n `51` status `ready` deltaP `45.2057` edge `1.3557` maxDD `-3.2901`
- `market_context_high->equity_4h` score `7.9971` n `51` status `ready` deltaP `35.6229` edge `0.4568` maxDD `-1.229`
- `market_context_high->index_24h` score `6.1471` n `51` status `ready` deltaP `40.1042` edge `0.2449` maxDD `0.0`
- `market_context_high->commodity_24h` score `6.126` n `51` status `ready` deltaP `40.8803` edge `0.6052` maxDD `-3.3879`
- `news_risk_high->fx_4h` score `3.3495` n `36` status `ready` deltaP `38.6687` edge `0.0313` maxDD `-0.1304`
- `news_risk_high->crypto_alt_4h` score `3.0511` n `36` status `ready` deltaP `16.9377` edge `0.5183` maxDD `-14.8704`
- `market_context_high->index_4h` score `2.0311` n `51` status `ready` deltaP `20.5255` edge `0.0601` maxDD `-0.214`
- `market_context_high->crypto_major_1h` score `1.9442` n `51` status `ready` deltaP `10.5906` edge `0.299` maxDD `-6.9613`
- `market_context_high->crypto_alt_1h` score `1.4426` n `51` status `ready` deltaP `7.2825` edge `0.2329` maxDD `-5.387`
- `news_risk_high->crypto_major_1h` score `0.646` n `48` status `ready` deltaP `5.6886` edge `0.1733` maxDD `-8.2723`
- `market_context_high->commodity_4h` score `0.4289` n `51` status `ready` deltaP `5.4429` edge `0.0757` maxDD `-1.0997`
- `market_context_high->fx_1h` score `0.3371` n `51` status `ready` deltaP `8.3304` edge `0.0009` maxDD `-0.2674`
- `news_risk_high->crypto_alt_1h` score `0.3306` n `48` status `ready` deltaP `-1.9087` edge `0.1681` maxDD `-6.039`
- `news_risk_high->metal_1h` score `0.1203` n `48` status `ready` deltaP `6.986` edge `0.0001` maxDD `-0.1665`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

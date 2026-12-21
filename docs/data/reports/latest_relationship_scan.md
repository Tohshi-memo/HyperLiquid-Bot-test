# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T11:16:43.730987+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8938`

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

- `market_context_high->commodity_4h` score `0.0271` n `103` status `ready` deltaP `12.1359` edge `0.0223` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.2047` n `103` status `ready` deltaP `1.9054` edge `0.007` maxDD `-0.3427`
- `market_context_high->fx_1h` score `-0.6379` n `103` status `ready` deltaP `-1.0072` edge `-0.0034` maxDD `-0.4438`
- `market_context_high->metal_1h` score `-0.6657` n `103` status `ready` deltaP `-0.8619` edge `-0.0043` maxDD `-0.6911`
- `market_context_high->fx_4h` score `-0.7612` n `103` status `ready` deltaP `4.6339` edge `-0.0012` maxDD `-0.516`
- `market_context_high->commodity_24h` score `-1.0181` n `100` status `ready` deltaP `5.4957` edge `-0.0673` maxDD `-2.3222`
- `market_context_high->metal_24h` score `-1.1764` n `100` status `ready` deltaP `-0.7496` edge `-0.0019` maxDD `-2.2908`
- `market_context_high->metal_4h` score `-1.3102` n `103` status `ready` deltaP `-4.7138` edge `-0.0108` maxDD `-1.7265`
- `market_context_high->crypto_alt_1h` score `-1.5781` n `103` status `ready` deltaP `-2.2005` edge `-0.0578` maxDD `-6.388`
- `market_context_high->index_4h` score `-1.5937` n `103` status `ready` deltaP `-13.5878` edge `-0.01` maxDD `-0.6326`
- `market_context_high->index_1h` score `-1.6264` n `103` status `ready` deltaP `-11.6185` edge `-0.0072` maxDD `-0.4036`
- `market_context_high->crypto_major_1h` score `-2.6572` n `103` status `ready` deltaP `-3.6975` edge `-0.0662` maxDD `-7.1131`
- `market_context_high->equity_1h` score `-3.3805` n `103` status `ready` deltaP `-14.0907` edge `-0.0759` maxDD `-3.616`
- `market_context_high->equity_4h` score `-3.9102` n `103` status `ready` deltaP `-19.453` edge `-0.1678` maxDD `-8.306`
- `market_context_high->index_24h` score `-3.9151` n `100` status `ready` deltaP `-16.5216` edge `-0.064` maxDD `-1.5022`
- `market_context_high->crypto_alt_4h` score `-4.0094` n `103` status `ready` deltaP `-5.6447` edge `-0.1687` maxDD `-18.6158`
- `market_context_high->fx_24h` score `-4.5944` n `100` status `ready` deltaP `-7.9326` edge `-0.0435` maxDD `-5.252`
- `market_context_high->crypto_major_4h` score `-5.8814` n `103` status `ready` deltaP `0.1406` edge `-0.1492` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-21.0994` n `100` status `ready` deltaP `-28.1209` edge `-1.0154` maxDD `-25.0998`
- `market_context_high->crypto_major_24h` score `-21.5948` n `100` status `ready` deltaP `-23.8411` edge `-1.3607` maxDD `-82.2472`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

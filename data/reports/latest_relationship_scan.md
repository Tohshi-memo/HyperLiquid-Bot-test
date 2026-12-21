# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T05:37:32.718916+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `9244`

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

- `market_context_high->commodity_24h` score `0.2372` n `83` status `ready` deltaP `17.8933` edge `-0.0189` maxDD `-1.45`
- `market_context_high->commodity_4h` score `0.0151` n `103` status `ready` deltaP `12.1359` edge `0.0213` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.239` n `103` status `ready` deltaP `1.3066` edge `0.0066` maxDD `-0.3427`
- `market_context_high->fx_1h` score `-0.626` n `103` status `ready` deltaP `-0.8575` edge `-0.0034` maxDD `-0.4438`
- `market_context_high->metal_1h` score `-0.6432` n `103` status `ready` deltaP `-0.5625` edge `-0.0034` maxDD `-0.6911`
- `market_context_high->fx_4h` score `-0.834` n `103` status `ready` deltaP `3.4144` edge `-0.0024` maxDD `-0.516`
- `market_context_high->metal_24h` score `-0.9919` n `83` status `ready` deltaP `-0.874` edge `0.0143` maxDD `-2.2908`
- `market_context_high->metal_4h` score `-1.3814` n `103` status `ready` deltaP `-5.9333` edge `-0.0118` maxDD `-1.7265`
- `market_context_high->index_4h` score `-1.4569` n `103` status `ready` deltaP `-11.3012` edge `-0.0077` maxDD `-0.6326`
- `market_context_high->index_1h` score `-1.5737` n `103` status `ready` deltaP `-11.0197` edge `-0.0068` maxDD `-0.4036`
- `market_context_high->crypto_alt_1h` score `-1.6397` n `103` status `ready` deltaP `-2.7993` edge `-0.0617` maxDD `-6.388`
- `market_context_high->crypto_major_1h` score `-2.692` n `103` status `ready` deltaP `-3.6975` edge `-0.0691` maxDD `-7.1131`
- `market_context_high->fx_24h` score `-3.0953` n `83` status `ready` deltaP `-5.146` edge `-0.0358` maxDD `-3.027`
- `market_context_high->equity_1h` score `-3.4473` n `103` status `ready` deltaP `-15.1343` edge `-0.0746` maxDD `-3.609`
- `market_context_high->equity_4h` score `-3.6386` n `103` status `ready` deltaP `-17.4713` edge `-0.1453` maxDD `-8.3768`
- `market_context_high->crypto_alt_4h` score `-4.0217` n `103` status `ready` deltaP `-5.3398` edge `-0.1723` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.4533` n `83` status `ready` deltaP `-23.6094` edge `-0.0616` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-5.8532` n `103` status `ready` deltaP `0.5979` edge `-0.1499` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-14.5226` n `83` status `ready` deltaP `-36.028` edge `-1.0649` maxDD `-25.2096`
- `market_context_high->crypto_major_24h` score `-16.2215` n `83` status `ready` deltaP `-18.9254` edge `-1.0782` maxDD `-58.0244`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

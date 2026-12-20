# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T23:51:48.638750+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `9420`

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

- `market_context_high->commodity_24h` score `1.2335` n `60` status `ready` deltaP `20.692` edge `0.0163` maxDD `-1.45`
- `market_context_high->commodity_4h` score `-0.0767` n `100` status `ready` deltaP `10.8476` edge `0.0188` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.2756` n `103` status `ready` deltaP `0.7078` edge `0.0059` maxDD `-0.3427`
- `market_context_high->fx_24h` score `-0.4518` n `60` status `ready` deltaP `7.5952` edge `-0.0206` maxDD `-1.0815`
- `market_context_high->metal_1h` score `-0.5871` n `103` status `ready` deltaP `0.186` edge `-0.0012` maxDD `-0.6911`
- `market_context_high->fx_1h` score `-0.6775` n `103` status `ready` deltaP `-1.4563` edge `-0.0037` maxDD `-0.4438`
- `market_context_high->fx_4h` score `-0.8665` n `100` status `ready` deltaP `2.9695` edge `-0.0036` maxDD `-0.516`
- `market_context_high->index_4h` score `-1.3824` n `100` status `ready` deltaP `-10.2866` edge `-0.0056` maxDD `-0.5779`
- `market_context_high->index_1h` score `-1.5186` n `103` status `ready` deltaP `-10.4209` edge `-0.0062` maxDD `-0.4036`
- `market_context_high->crypto_alt_1h` score `-1.7262` n `103` status `ready` deltaP `-3.3981` edge `-0.0688` maxDD `-6.388`
- `market_context_high->metal_4h` score `-2.0833` n `100` status `ready` deltaP `-5.8293` edge `-0.009` maxDD `-1.7265`
- `market_context_high->metal_24h` score `-2.1664` n `60` status `ready` deltaP `-15.0` edge `0.0106` maxDD `-2.2908`
- `market_context_high->crypto_major_1h` score `-2.7915` n `103` status `ready` deltaP `-4.2963` edge `-0.0734` maxDD `-7.1131`
- `market_context_high->index_24h` score `-2.9605` n `60` status `ready` deltaP `-28.2411` edge `-0.044` maxDD `-1.1157`
- `market_context_high->equity_1h` score `-3.2447` n `103` status `ready` deltaP `-13.9367` edge `-0.0657` maxDD `-3.609`
- `market_context_high->equity_4h` score `-3.4846` n `100` status `ready` deltaP `-17.4207` edge `-0.1259` maxDD `-8.3768`
- `market_context_high->crypto_alt_4h` score `-4.0799` n `100` status `ready` deltaP `-5.5244` edge `-0.1835` maxDD `-18.2189`
- `market_context_high->crypto_major_4h` score `-5.9257` n `100` status `ready` deltaP `0.9512` edge `-0.1583` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-9.1428` n `60` status `ready` deltaP `-7.9239` edge `-0.6903` maxDD `-29.6557`
- `market_context_high->equity_24h` score `-13.0373` n `60` status `ready` deltaP `-42.5202` edge `-0.9418` maxDD `-20.0281`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

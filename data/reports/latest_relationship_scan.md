# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T15:22:33.303585+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8962`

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

- `market_context_high->commodity_4h` score `-0.2287` n `103` status `ready` deltaP `10.1542` edge `0.0142` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.2772` n `103` status `ready` deltaP `0.8575` edge `0.0047` maxDD `-0.3427`
- `market_context_high->metal_1h` score `-0.5669` n `103` status `ready` deltaP `0.7848` edge `-0.0026` maxDD `-0.6911`
- `market_context_high->fx_1h` score `-0.7913` n `103` status `ready` deltaP `-2.8036` edge `-0.0042` maxDD `-0.4438`
- `market_context_high->fx_4h` score `-0.9138` n `103` status `ready` deltaP `2.1948` edge `-0.0045` maxDD `-0.516`
- `market_context_high->metal_24h` score `-1.0977` n `100` status `ready` deltaP `0.114` edge `-0.0011` maxDD `-2.2908`
- `market_context_high->commodity_24h` score `-1.2304` n `100` status `ready` deltaP `3.4231` edge `-0.0807` maxDD `-2.3222`
- `market_context_high->metal_4h` score `-1.3319` n `103` status `ready` deltaP `-4.5613` edge `-0.0146` maxDD `-1.7265`
- `market_context_high->crypto_alt_1h` score `-1.4963` n `103` status `ready` deltaP `-1.3023` edge `-0.0533` maxDD `-6.388`
- `market_context_high->index_1h` score `-1.4982` n `103` status `ready` deltaP `-10.2712` edge `-0.0055` maxDD `-0.4036`
- `market_context_high->index_4h` score `-1.5631` n `103` status `ready` deltaP `-13.2829` edge `-0.0081` maxDD `-0.6326`
- `market_context_high->crypto_major_1h` score `-2.5157` n `103` status `ready` deltaP `-2.6496` edge `-0.0614` maxDD `-7.1131`
- `market_context_high->equity_1h` score `-3.0035` n `103` status `ready` deltaP `-12.5211` edge `-0.0563` maxDD `-3.508`
- `market_context_high->equity_4h` score `-3.5734` n `103` status `ready` deltaP `-18.2335` edge `-0.1392` maxDD `-7.7897`
- `market_context_high->crypto_alt_4h` score `-3.8917` n `103` status `ready` deltaP `-4.73` edge `-0.1597` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.1715` n `100` status `ready` deltaP `-18.7668` edge `-0.0704` maxDD `-1.5022`
- `market_context_high->fx_24h` score `-4.3109` n `100` status `ready` deltaP `-5.1693` edge `-0.0383` maxDD `-5.252`
- `market_context_high->crypto_major_4h` score `-5.6412` n `103` status `ready` deltaP `1.2077` edge `-0.1363` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-21.1121` n `100` status `ready` deltaP `-30.5389` edge `-1.0194` maxDD `-23.5744`
- `market_context_high->crypto_major_24h` score `-21.5535` n `100` status `ready` deltaP `-23.8411` edge `-1.3554` maxDD `-82.2472`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

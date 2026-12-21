# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T15:07:37.251152+00:00`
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

- `market_context_high->commodity_4h` score `-0.2251` n `103` status `ready` deltaP `10.1542` edge `0.0145` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.2787` n `103` status `ready` deltaP `0.8575` edge `0.0045` maxDD `-0.3427`
- `market_context_high->metal_1h` score `-0.5653` n `103` status `ready` deltaP `0.7848` edge `-0.0024` maxDD `-0.6911`
- `market_context_high->fx_1h` score `-0.7793` n `103` status `ready` deltaP `-2.6539` edge `-0.0042` maxDD `-0.4438`
- `market_context_high->fx_4h` score `-0.9043` n `103` status `ready` deltaP `2.3473` edge `-0.0043` maxDD `-0.516`
- `market_context_high->metal_24h` score `-1.0989` n `100` status `ready` deltaP `0.114` edge `-0.0012` maxDD `-2.2908`
- `market_context_high->commodity_24h` score `-1.2151` n `100` status `ready` deltaP `3.5959` edge `-0.0799` maxDD `-2.3222`
- `market_context_high->metal_4h` score `-1.3296` n `103` status `ready` deltaP `-4.5613` edge `-0.0143` maxDD `-1.7265`
- `market_context_high->crypto_alt_1h` score `-1.5088` n `103` status `ready` deltaP `-1.452` edge `-0.0539` maxDD `-6.388`
- `market_context_high->index_1h` score `-1.515` n `103` status `ready` deltaP `-10.4209` edge `-0.0059` maxDD `-0.4036`
- `market_context_high->index_4h` score `-1.5638` n `103` status `ready` deltaP `-13.2829` edge `-0.0082` maxDD `-0.6326`
- `market_context_high->crypto_major_1h` score `-2.5361` n `103` status `ready` deltaP `-2.7993` edge `-0.0621` maxDD `-7.1131`
- `market_context_high->equity_1h` score `-3.0623` n `103` status `ready` deltaP `-12.6708` edge `-0.0602` maxDD `-3.508`
- `market_context_high->equity_4h` score `-3.582` n `103` status `ready` deltaP `-18.2335` edge `-0.1403` maxDD `-7.7897`
- `market_context_high->crypto_alt_4h` score `-3.887` n `103` status `ready` deltaP `-4.73` edge `-0.1591` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.1679` n `100` status `ready` deltaP `-18.7668` edge `-0.0701` maxDD `-1.5022`
- `market_context_high->fx_24h` score `-4.3296` n `100` status `ready` deltaP `-5.342` edge `-0.0387` maxDD `-5.252`
- `market_context_high->crypto_major_4h` score `-5.6316` n `103` status `ready` deltaP `1.2077` edge `-0.1355` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-21.0965` n `100` status `ready` deltaP `-30.5389` edge `-1.0181` maxDD `-23.5744`
- `market_context_high->crypto_major_24h` score `-21.5449` n `100` status `ready` deltaP `-23.8411` edge `-1.3543` maxDD `-82.2472`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

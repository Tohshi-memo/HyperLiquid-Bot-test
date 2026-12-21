# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T02:37:29.909313+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `9226`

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

- `market_context_high->commodity_24h` score `0.0893` n `71` status `ready` deltaP `14.8751` edge `-0.0071` maxDD `-1.45`
- `market_context_high->commodity_4h` score `0.0783` n `103` status `ready` deltaP `12.8208` edge `0.022` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.2764` n `103` status `ready` deltaP `0.7078` edge `0.0058` maxDD `-0.3427`
- `market_context_high->metal_1h` score `-0.6151` n `103` status `ready` deltaP `-0.1134` edge `-0.0028` maxDD `-0.6911`
- `market_context_high->fx_1h` score `-0.7553` n `103` status `ready` deltaP `-2.3545` edge `-0.0042` maxDD `-0.4438`
- `market_context_high->fx_4h` score `-0.9143` n `103` status `ready` deltaP `2.125` edge `-0.0041` maxDD `-0.516`
- `market_context_high->metal_4h` score `-1.3787` n `103` status `ready` deltaP `-5.8519` edge `-0.012` maxDD `-1.7265`
- `market_context_high->metal_24h` score `-1.3943` n `71` status `ready` deltaP `-6.7431` edge `0.0199` maxDD `-2.2908`
- `market_context_high->index_4h` score `-1.403` n `103` status `ready` deltaP `-10.4594` edge `-0.0064` maxDD `-0.6326`
- `market_context_high->index_1h` score `-1.4815` n `103` status `ready` deltaP `-9.9718` edge `-0.0061` maxDD `-0.4036`
- `market_context_high->crypto_alt_1h` score `-1.6459` n `103` status `ready` deltaP `-2.6496` edge `-0.0635` maxDD `-6.388`
- `market_context_high->fx_24h` score `-1.8249` n `71` status `ready` deltaP `-0.4986` edge `-0.0271` maxDD `-1.7319`
- `market_context_high->crypto_major_1h` score `-2.7279` n `103` status `ready` deltaP `-3.8472` edge `-0.0711` maxDD `-7.1131`
- `market_context_high->equity_1h` score `-3.2471` n `103` status `ready` deltaP `-13.787` edge `-0.0669` maxDD `-3.609`
- `market_context_high->index_24h` score `-3.3415` n `71` status `ready` deltaP `-32.533` edge `-0.0594` maxDD `-1.5022`
- `market_context_high->equity_4h` score `-3.4989` n `103` status `ready` deltaP `-16.9304` edge `-0.131` maxDD `-8.3768`
- `market_context_high->crypto_alt_4h` score `-4.0662` n `103` status `ready` deltaP `-5.4159` edge `-0.1775` maxDD `-18.6158`
- `market_context_high->crypto_major_4h` score `-6.1052` n `103` status `ready` deltaP `-0.693` edge `-0.1623` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-13.2432` n `71` status `ready` deltaP `-14.0383` edge `-0.9294` maxDD `-45.9884`
- `market_context_high->equity_24h` score `-15.1827` n `71` status `ready` deltaP `-45.7661` edge `-1.0846` maxDD `-25.2096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

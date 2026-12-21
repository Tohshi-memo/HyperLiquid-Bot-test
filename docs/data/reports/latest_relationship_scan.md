# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T11:52:36.674099+00:00`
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

- `market_context_high->commodity_4h` score `-0.0105` n `103` status `ready` deltaP `11.831` edge `0.0212` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.2156` n `103` status `ready` deltaP `1.7557` edge `0.0066` maxDD `-0.3427`
- `market_context_high->metal_1h` score `-0.6455` n `103` status `ready` deltaP `-0.5625` edge `-0.0037` maxDD `-0.6911`
- `market_context_high->fx_1h` score `-0.6511` n `103` status `ready` deltaP `-1.1569` edge `-0.0035` maxDD `-0.4438`
- `market_context_high->fx_4h` score `-0.7802` n `103` status `ready` deltaP `4.329` edge `-0.0016` maxDD `-0.516`
- `market_context_high->commodity_24h` score `-1.0555` n `100` status `ready` deltaP `5.1503` edge `-0.0698` maxDD `-2.3222`
- `market_context_high->metal_24h` score `-1.1277` n `100` status `ready` deltaP `-0.2314` edge `-0.0013` maxDD `-2.2908`
- `market_context_high->metal_4h` score `-1.2889` n `103` status `ready` deltaP `-4.4089` edge `-0.0101` maxDD `-1.7265`
- `market_context_high->crypto_alt_1h` score `-1.5656` n `103` status `ready` deltaP `-2.0508` edge `-0.0572` maxDD `-6.388`
- `market_context_high->index_4h` score `-1.5985` n `103` status `ready` deltaP `-13.7402` edge `-0.0096` maxDD `-0.6326`
- `market_context_high->index_1h` score `-1.6132` n `103` status `ready` deltaP `-11.4688` edge `-0.0071` maxDD `-0.4036`
- `market_context_high->crypto_major_1h` score `-2.6608` n `103` status `ready` deltaP `-3.6975` edge `-0.0665` maxDD `-7.1131`
- `market_context_high->equity_1h` score `-3.3373` n `103` status `ready` deltaP `-13.7913` edge `-0.0743` maxDD `-3.616`
- `market_context_high->equity_4h` score `-3.8515` n `103` status `ready` deltaP `-19.1481` edge `-0.1623` maxDD `-8.306`
- `market_context_high->index_24h` score `-3.9547` n `100` status `ready` deltaP `-16.867` edge `-0.065` maxDD `-1.5022`
- `market_context_high->crypto_alt_4h` score `-3.9663` n `103` status `ready` deltaP `-5.3398` edge `-0.1652` maxDD `-18.6158`
- `market_context_high->fx_24h` score `-4.5596` n `100` status `ready` deltaP `-7.5872` edge `-0.0429` maxDD `-5.252`
- `market_context_high->crypto_major_4h` score `-5.8042` n `103` status `ready` deltaP `0.4455` edge `-0.1448` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-21.2339` n `100` status `ready` deltaP `-28.4663` edge `-1.0243` maxDD `-25.0998`
- `market_context_high->crypto_major_24h` score `-21.6221` n `100` status `ready` deltaP `-23.8411` edge `-1.3642` maxDD `-82.2472`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

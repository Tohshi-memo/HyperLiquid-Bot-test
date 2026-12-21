# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T20:52:32.409540+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `9089`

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

- `market_context_high->commodity_1h` score `-0.3979` n `109` status `ready` deltaP `-1.0575` edge `0.0025` maxDD `-0.3836`
- `market_context_high->commodity_4h` score `-0.4398` n `103` status `ready` deltaP `8.3249` edge `0.0088` maxDD `-0.4094`
- `market_context_high->fx_1h` score `-0.4976` n `109` status `ready` deltaP `0.7773` edge `-0.0036` maxDD `-0.4438`
- `market_context_high->metal_1h` score `-0.5377` n `109` status `ready` deltaP `1.5258` edge `-0.0038` maxDD `-0.6911`
- `market_context_high->metal_24h` score `-0.5899` n `100` status `ready` deltaP `3.5667` edge `0.0182` maxDD `-2.2908`
- `market_context_high->index_1h` score `-0.8799` n `109` status `ready` deltaP `-8.3585` edge `-0.0062` maxDD `-0.4036`
- `market_context_high->fx_4h` score `-0.8877` n `103` status `ready` deltaP `2.6522` edge `-0.0042` maxDD `-0.516`
- `market_context_high->metal_4h` score `-1.3752` n `103` status `ready` deltaP `-5.0187` edge `-0.0171` maxDD `-1.7265`
- `market_context_high->commodity_24h` score `-1.6037` n `100` status `ready` deltaP `-0.2322` edge `-0.1042` maxDD `-2.3222`
- `market_context_high->index_4h` score `-1.6397` n `103` status `ready` deltaP `-14.5024` edge `-0.0098` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-1.668` n `109` status `ready` deltaP `-2.6314` edge `-0.0614` maxDD `-6.792`
- `market_context_high->crypto_major_1h` score `-3.1085` n `109` status `ready` deltaP `-5.3645` edge `-0.0699` maxDD `-7.937`
- `market_context_high->equity_1h` score `-3.425` n `109` status `ready` deltaP `-15.003` edge `-0.0727` maxDD `-3.6825`
- `market_context_high->equity_4h` score `-3.8076` n `103` status `ready` deltaP `-19.6054` edge `-0.1606` maxDD `-7.748`
- `market_context_high->fx_24h` score `-3.8617` n `100` status `ready` deltaP `-1.4887` edge `-0.0254` maxDD `-5.252`
- `market_context_high->crypto_alt_4h` score `-4.1225` n `103` status `ready` deltaP `-4.73` edge `-0.1893` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.3644` n `100` status `ready` deltaP `-19.8579` edge `-0.0792` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-5.9786` n `103` status `ready` deltaP `1.0552` edge `-0.1634` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-21.4529` n `100` status `ready` deltaP `-24.0069` edge `-1.3414` maxDD `-82.2472`
- `market_context_high->equity_24h` score `-21.7389` n `100` status `ready` deltaP `-31.8302` edge `-1.0646` maxDD `-23.4483`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

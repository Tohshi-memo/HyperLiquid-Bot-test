# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T14:37:29.748598+00:00`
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

- `market_context_high->commodity_4h` score `-0.2021` n `103` status `ready` deltaP `10.3066` edge `0.0154` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.2803` n `103` status `ready` deltaP `0.8575` edge `0.0043` maxDD `-0.3427`
- `market_context_high->metal_1h` score `-0.5528` n `103` status `ready` deltaP `0.9345` edge `-0.0018` maxDD `-0.6911`
- `market_context_high->fx_1h` score `-0.7529` n `103` status `ready` deltaP `-2.3545` edge `-0.004` maxDD `-0.4438`
- `market_context_high->fx_4h` score `-0.8845` n `103` status `ready` deltaP `2.6522` edge `-0.0038` maxDD `-0.516`
- `market_context_high->metal_24h` score `-1.0917` n `100` status `ready` deltaP `0.114` edge `-0.0006` maxDD `-2.2908`
- `market_context_high->commodity_24h` score `-1.1855` n `100` status `ready` deltaP `3.9413` edge `-0.0784` maxDD `-2.3222`
- `market_context_high->metal_4h` score `-1.3218` n `103` status `ready` deltaP `-4.5613` edge `-0.0133` maxDD `-1.7265`
- `market_context_high->crypto_alt_1h` score `-1.5189` n `103` status `ready` deltaP `-1.6017` edge `-0.0542` maxDD `-6.388`
- `market_context_high->index_1h` score `-1.533` n `103` status `ready` deltaP `-10.5706` edge `-0.0064` maxDD `-0.4036`
- `market_context_high->index_4h` score `-1.5646` n `103` status `ready` deltaP `-13.2829` edge `-0.0083` maxDD `-0.6326`
- `market_context_high->crypto_major_1h` score `-2.5493` n `103` status `ready` deltaP `-2.949` edge `-0.0622` maxDD `-7.1131`
- `market_context_high->equity_1h` score `-3.175` n `103` status `ready` deltaP `-12.9702` edge `-0.0676` maxDD `-3.508`
- `market_context_high->equity_4h` score `-3.5999` n `103` status `ready` deltaP `-18.2335` edge `-0.1426` maxDD `-7.7897`
- `market_context_high->crypto_alt_4h` score `-3.8714` n `103` status `ready` deltaP `-4.73` edge `-0.1571` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.1481` n `100` status `ready` deltaP `-18.5941` edge `-0.0696` maxDD `-1.5022`
- `market_context_high->fx_24h` score `-4.3656` n `100` status `ready` deltaP `-5.6874` edge `-0.0394` maxDD `-5.252`
- `market_context_high->crypto_major_4h` score `-5.6064` n `103` status `ready` deltaP `1.2077` edge `-0.1334` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-21.049` n `100` status `ready` deltaP `-30.3661` edge `-1.0153` maxDD `-23.5744`
- `market_context_high->crypto_major_24h` score `-21.5332` n `100` status `ready` deltaP `-23.8411` edge `-1.3528` maxDD `-82.2472`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

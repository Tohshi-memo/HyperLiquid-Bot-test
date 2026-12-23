# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T13:37:30.397512+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10066`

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

- `market_context_high->fx_1h` score `-0.2677` n `117` status `ready` deltaP `3.0785` edge `-0.0009` maxDD `-0.3548`
- `market_context_high->metal_24h` score `-0.3496` n `103` status `ready` deltaP `5.9769` edge `0.0148` maxDD `-2.9576`
- `market_context_high->commodity_1h` score `-0.776` n `117` status `ready` deltaP `-5.063` edge `-0.0102` maxDD `-1.1093`
- `market_context_high->fx_4h` score `-0.7888` n `117` status `ready` deltaP `4.0911` edge `0.0019` maxDD `-0.7573`
- `market_context_high->commodity_4h` score `-0.8146` n `117` status `ready` deltaP `3.4814` edge `-0.0159` maxDD `-1.2732`
- `market_context_high->metal_1h` score `-1.3685` n `117` status `ready` deltaP `-3.5276` edge `-0.0089` maxDD `-1.1966`
- `market_context_high->index_4h` score `-1.6901` n `117` status `ready` deltaP `-14.2173` edge `-0.0142` maxDD `-0.9491`
- `market_context_high->index_1h` score `-1.9561` n `117` status `ready` deltaP `-12.0938` edge `-0.0118` maxDD `-0.9799`
- `market_context_high->commodity_24h` score `-2.5771` n `103` status `ready` deltaP `-2.235` edge `-0.1` maxDD `-2.3222`
- `market_context_high->metal_4h` score `-2.6221` n `117` status `ready` deltaP `-7.2924` edge `-0.0322` maxDD `-2.6821`
- `market_context_high->fx_24h` score `-3.8146` n `103` status `ready` deltaP `-1.372` edge `-0.0143` maxDD `-4.8882`
- `market_context_high->index_24h` score `-3.8821` n `103` status `ready` deltaP `-17.2802` edge `-0.0562` maxDD `-1.5022`
- `market_context_high->equity_4h` score `-4.2742` n `117` status `ready` deltaP `-18.1259` edge `-0.1655` maxDD `-12.931`
- `market_context_high->crypto_major_4h` score `-4.5055` n `117` status `ready` deltaP `-1.9465` edge `-0.2573` maxDD `-17.9215`
- `market_context_high->equity_1h` score `-5.1416` n `117` status `ready` deltaP `-17.6954` edge `-0.1151` maxDD `-10.2987`
- `market_context_high->crypto_alt_1h` score `-5.5116` n `117` status `ready` deltaP `-11.0267` edge `-0.1382` maxDD `-13.8071`
- `market_context_high->crypto_major_1h` score `-6.8421` n `117` status `ready` deltaP `-13.5908` edge `-0.1734` maxDD `-15.4933`
- `market_context_high->crypto_alt_4h` score `-7.7591` n `117` status `ready` deltaP `-6.2253` edge `-0.2537` maxDD `-22.1109`
- `market_context_high->equity_24h` score `-9.8248` n `103` status `ready` deltaP `-18.2123` edge `-0.6034` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-41.331` n `103` status `ready` deltaP `-30.6146` edge `-1.8317` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

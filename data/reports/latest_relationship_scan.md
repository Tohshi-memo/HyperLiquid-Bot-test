# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T21:37:31.399897+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8670`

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

- `market_context_high->commodity_1h` score `-0.4251` n `109` status `ready` deltaP `-1.5066` edge `0.002` maxDD `-0.3836`
- `market_context_high->commodity_4h` score `-0.4932` n `103` status `ready` deltaP `7.8676` edge `0.0074` maxDD `-0.4094`
- `market_context_high->fx_1h` score `-0.4976` n `109` status `ready` deltaP `0.7773` edge `-0.0036` maxDD `-0.4438`
- `market_context_high->metal_24h` score `-0.5063` n `100` status `ready` deltaP `4.0867` edge `0.0217` maxDD `-2.2908`
- `market_context_high->metal_1h` score `-0.5626` n `109` status `ready` deltaP `1.0767` edge `-0.004` maxDD `-0.6911`
- `market_context_high->fx_4h` score `-0.879` n `103` status `ready` deltaP `2.8046` edge `-0.0041` maxDD `-0.516`
- `market_context_high->index_1h` score `-0.9055` n `109` status `ready` deltaP `-8.8076` edge `-0.0065` maxDD `-0.4036`
- `market_context_high->metal_4h` score `-1.3665` n `103` status `ready` deltaP `-4.8662` edge `-0.017` maxDD `-1.7265`
- `market_context_high->commodity_24h` score `-1.6596` n `100` status `ready` deltaP `-0.7522` edge `-0.1079` maxDD `-2.3222`
- `market_context_high->index_4h` score `-1.6674` n `103` status `ready` deltaP `-14.9597` edge `-0.0103` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-1.7178` n `109` status `ready` deltaP `-3.0805` edge `-0.0648` maxDD `-6.792`
- `market_context_high->crypto_major_1h` score `-3.1888` n `109` status `ready` deltaP `-5.8136` edge `-0.0736` maxDD `-7.937`
- `market_context_high->equity_1h` score `-3.4969` n `109` status `ready` deltaP `-15.4521` edge `-0.0757` maxDD `-3.6825`
- `market_context_high->fx_24h` score `-3.7973` n `100` status `ready` deltaP `-0.9688` edge `-0.0235` maxDD `-5.252`
- `market_context_high->equity_4h` score `-3.8579` n `103` status `ready` deltaP `-20.0627` edge `-0.164` maxDD `-7.748`
- `market_context_high->crypto_alt_4h` score `-4.2109` n `103` status `ready` deltaP `-5.0349` edge `-0.1986` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.4192` n `100` status `ready` deltaP `-20.3778` edge `-0.0803` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-6.0626` n `103` status `ready` deltaP `1.0552` edge `-0.1704` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-21.3663` n `100` status `ready` deltaP `-24.0069` edge `-1.3303` maxDD `-82.2472`
- `market_context_high->equity_24h` score `-21.8465` n `100` status `ready` deltaP `-32.3501` edge `-1.0701` maxDD `-23.4483`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

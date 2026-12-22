# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T16:07:27.633815+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8250`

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

- `market_context_high->metal_24h` score `0.264` n `103` status `ready` deltaP `8.33` edge `0.0576` maxDD `-2.2908`
- `market_context_high->fx_1h` score `-0.3682` n `109` status `ready` deltaP `2.2743` edge `-0.0028` maxDD `-0.4438`
- `market_context_high->commodity_1h` score `-0.528` n `109` status `ready` deltaP `-2.5545` edge `-0.0042` maxDD `-0.3836`
- `market_context_high->metal_1h` score `-0.54` n `109` status `ready` deltaP `1.0767` edge `-0.0011` maxDD `-0.6911`
- `market_context_high->index_1h` score `-0.7506` n `109` status `ready` deltaP `-5.9633` edge `-0.0056` maxDD `-0.4036`
- `market_context_high->metal_4h` score `-0.8155` n `109` status `ready` deltaP `2.7453` edge `0.0029` maxDD `-1.7265`
- `market_context_high->commodity_4h` score `-0.9647` n `109` status `ready` deltaP `5.3787` edge `-0.0153` maxDD `-0.4094`
- `market_context_high->fx_4h` score `-1.2359` n `109` status `ready` deltaP `3.6739` edge `-0.0002` maxDD `-0.516`
- `market_context_high->index_4h` score `-1.342` n `109` status `ready` deltaP `-9.4666` edge `-0.0052` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-1.816` n `109` status `ready` deltaP `-3.9787` edge `-0.0714` maxDD `-6.792`
- `market_context_high->commodity_24h` score `-2.4674` n `103` status `ready` deltaP `-6.4017` edge `-0.1738` maxDD `-2.3222`
- `market_context_high->equity_4h` score `-3.0571` n `109` status `ready` deltaP `-14.0537` edge `-0.1014` maxDD `-7.748`
- `market_context_high->equity_1h` score `-3.1122` n `109` status `ready` deltaP `-12.7575` edge `-0.0616` maxDD `-3.6825`
- `market_context_high->crypto_major_1h` score `-3.4407` n `109` status `ready` deltaP `-6.8615` edge `-0.0876` maxDD `-7.937`
- `market_context_high->fx_24h` score `-3.6222` n `103` status `ready` deltaP `1.4832` edge `-0.0092` maxDD `-5.5361`
- `market_context_high->crypto_alt_4h` score `-4.0096` n `109` status `ready` deltaP `-2.9034` edge `-0.187` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.4001` n `103` status `ready` deltaP `-20.83` edge `-0.0757` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-6.0488` n `109` status `ready` deltaP `0.9272` edge `-0.1684` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-18.7663` n `103` status `ready` deltaP `-25.4079` edge `-0.8597` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-21.3311` n `103` status `ready` deltaP `-20.2754` edge `-1.2421` maxDD `-89.9319`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

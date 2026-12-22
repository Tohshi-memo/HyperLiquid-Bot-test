# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T15:07:37.635824+00:00`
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

- `market_context_high->metal_24h` score `0.2916` n `103` status `ready` deltaP `8.33` edge `0.0599` maxDD `-2.2908`
- `market_context_high->fx_1h` score `-0.3814` n `109` status `ready` deltaP `2.1246` edge `-0.0029` maxDD `-0.4438`
- `market_context_high->commodity_1h` score `-0.4961` n `109` status `ready` deltaP `-2.1054` edge `-0.0031` maxDD `-0.3836`
- `market_context_high->metal_1h` score `-0.5267` n `109` status `ready` deltaP `1.2264` edge `-0.0004` maxDD `-0.6911`
- `market_context_high->index_1h` score `-0.7319` n `109` status `ready` deltaP `-5.6639` edge `-0.0052` maxDD `-0.4036`
- `market_context_high->metal_4h` score `-0.8123` n `109` status `ready` deltaP `2.7453` edge `0.0033` maxDD `-1.7265`
- `market_context_high->commodity_4h` score `-0.8655` n `109` status `ready` deltaP `5.9885` edge `-0.0111` maxDD `-0.4094`
- `market_context_high->fx_4h` score `-1.2639` n `109` status `ready` deltaP `3.3691` edge `-0.0005` maxDD `-0.516`
- `market_context_high->index_4h` score `-1.3135` n `109` status `ready` deltaP `-9.0093` edge `-0.0046` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-1.7817` n `109` status `ready` deltaP `-3.6793` edge `-0.069` maxDD `-6.792`
- `market_context_high->commodity_24h` score `-2.437` n `103` status `ready` deltaP `-6.4017` edge `-0.1699` maxDD `-2.3222`
- `market_context_high->equity_4h` score `-3.0523` n `109` status `ready` deltaP `-13.9013` edge `-0.1018` maxDD `-7.748`
- `market_context_high->equity_1h` score `-3.0882` n `109` status `ready` deltaP `-12.6078` edge `-0.0606` maxDD `-3.6825`
- `market_context_high->crypto_major_1h` score `-3.4023` n `109` status `ready` deltaP `-6.7118` edge `-0.0854` maxDD `-7.937`
- `market_context_high->fx_24h` score `-3.621` n `103` status `ready` deltaP `1.4832` edge `-0.0091` maxDD `-5.5361`
- `market_context_high->crypto_alt_4h` score `-4.0496` n `109` status `ready` deltaP `-3.2082` edge `-0.1901` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.4109` n `103` status `ready` deltaP `-20.83` edge `-0.0766` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-6.1864` n `109` status `ready` deltaP `0.3174` edge `-0.1758` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-19.0702` n `103` status `ready` deltaP `-26.1024` edge `-0.8804` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-21.2058` n `103` status `ready` deltaP `-20.1018` edge `-1.2272` maxDD `-89.9319`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

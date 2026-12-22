# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T05:37:44.743009+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8394`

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

- `market_context_high->metal_24h` score `0.0927` n `103` status `ready` deltaP `7.8091` edge `0.0468` maxDD `-2.2908`
- `market_context_high->commodity_4h` score `-0.2265` n `109` status `ready` deltaP `10.2568` edge `0.0137` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.3893` n `109` status `ready` deltaP `-0.9078` edge `0.0026` maxDD `-0.3836`
- `market_context_high->fx_1h` score `-0.4269` n `109` status `ready` deltaP `1.5258` edge `-0.0027` maxDD `-0.4438`
- `market_context_high->metal_1h` score `-0.54` n `109` status `ready` deltaP `1.0767` edge `-0.0011` maxDD `-0.6911`
- `market_context_high->index_1h` score `-0.8643` n `109` status `ready` deltaP `-8.0591` edge `-0.0062` maxDD `-0.4036`
- `market_context_high->metal_4h` score `-1.0135` n `109` status `ready` deltaP `0.0014` edge `-0.0042` maxDD `-1.7265`
- `market_context_high->fx_4h` score `-1.2969` n `109` status `ready` deltaP `2.9118` edge `-0.0002` maxDD `-0.516`
- `market_context_high->index_4h` score `-1.4605` n `109` status `ready` deltaP `-11.2959` edge `-0.0082` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-1.8425` n `109` status `ready` deltaP `-4.1284` edge `-0.0738` maxDD `-6.792`
- `market_context_high->commodity_24h` score `-1.9025` n `103` status `ready` deltaP `-3.2767` edge `-0.1222` maxDD `-2.3222`
- `market_context_high->equity_1h` score `-3.3663` n `109` status `ready` deltaP `-14.5539` edge `-0.0708` maxDD `-3.6825`
- `market_context_high->crypto_major_1h` score `-3.4994` n `109` status `ready` deltaP `-7.0112` edge `-0.0915` maxDD `-7.937`
- `market_context_high->equity_4h` score `-3.5822` n `109` status `ready` deltaP `-16.9501` edge `-0.1494` maxDD `-7.748`
- `market_context_high->fx_24h` score `-3.5841` n `103` status `ready` deltaP `2.0041` edge `-0.0095` maxDD `-5.5361`
- `market_context_high->crypto_alt_4h` score `-4.3896` n `109` status `ready` deltaP `-4.8851` edge `-0.2225` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.594` n `103` status `ready` deltaP `-21.0036` edge `-0.0907` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-6.8556` n `109` status `ready` deltaP `-1.207` edge `-0.2214` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-22.0641` n `103` status `ready` deltaP `-23.2268` edge `-1.3164` maxDD `-89.9319`
- `market_context_high->equity_24h` score `-22.2164` n `103` status `ready` deltaP `-32.6996` edge `-1.0986` maxDD `-23.4483`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

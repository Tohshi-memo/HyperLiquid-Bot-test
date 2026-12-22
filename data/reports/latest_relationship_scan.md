# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T00:52:32.611618+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8622`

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

- `market_context_high->metal_24h` score `-0.3559` n `103` status `ready` deltaP `4.7669` edge `0.0297` maxDD `-2.2908`
- `market_context_high->commodity_1h` score `-0.4462` n `109` status `ready` deltaP `-1.806` edge `0.0013` maxDD `-0.3836`
- `market_context_high->commodity_4h` score `-0.4742` n `109` status `ready` deltaP `7.9702` edge `0.0083` maxDD `-0.4094`
- `market_context_high->fx_1h` score `-0.5575` n `109` status `ready` deltaP `0.0288` edge `-0.0036` maxDD `-0.4438`
- `market_context_high->metal_1h` score `-0.6023` n `109` status `ready` deltaP `0.3282` edge `-0.0041` maxDD `-0.6911`
- `market_context_high->index_1h` score `-0.897` n `109` status `ready` deltaP `-8.6579` edge `-0.0064` maxDD `-0.4036`
- `market_context_high->metal_4h` score `-1.1963` n `109` status `ready` deltaP `-2.1328` edge `-0.0134` maxDD `-1.7265`
- `market_context_high->fx_4h` score `-1.344` n `109` status `ready` deltaP `2.6069` edge `-0.0021` maxDD `-0.516`
- `market_context_high->index_4h` score `-1.5887` n `109` status `ready` deltaP `-13.43` edge `-0.0104` maxDD `-0.6326`
- `market_context_high->commodity_24h` score `-1.7655` n `103` status `ready` deltaP `-1.7819` edge `-0.1146` maxDD `-2.3222`
- `market_context_high->crypto_alt_1h` score `-1.8137` n `109` status `ready` deltaP `-3.6793` edge `-0.0731` maxDD `-6.792`
- `market_context_high->crypto_major_1h` score `-3.376` n `109` status `ready` deltaP `-6.2627` edge `-0.0862` maxDD `-7.937`
- `market_context_high->equity_1h` score `-3.4874` n `109` status `ready` deltaP `-15.3024` edge `-0.0759` maxDD `-3.6825`
- `market_context_high->fx_24h` score `-3.817` n `103` status `ready` deltaP `0.323` edge `-0.0177` maxDD `-5.5361`
- `market_context_high->equity_4h` score `-3.8428` n `109` status `ready` deltaP `-18.9318` edge `-0.1696` maxDD `-7.748`
- `market_context_high->crypto_alt_4h` score `-4.2015` n `109` status `ready` deltaP `-3.818` edge `-0.2055` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.5552` n `103` status `ready` deltaP `-21.058` edge `-0.0871` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-6.112` n `109` status `ready` deltaP `1.2321` edge `-0.1757` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-22.2563` n `103` status `ready` deltaP `-32.9138` edge `-1.1005` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-22.403` n `103` status `ready` deltaP `-24.3593` edge `-1.3523` maxDD `-89.9319`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T16:22:42.080947+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8365`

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

- `market_context_high->metal_24h` score `0.2604` n `103` status `ready` deltaP `8.33` edge `0.0573` maxDD `-2.2908`
- `market_context_high->fx_1h` score `-0.396` n `110` status `ready` deltaP `1.957` edge `-0.003` maxDD `-0.4438`
- `market_context_high->commodity_1h` score `-0.5127` n `110` status `ready` deltaP `-2.2455` edge `-0.0043` maxDD `-0.3836`
- `market_context_high->metal_1h` score `-0.5658` n `110` status `ready` deltaP `0.7594` edge `-0.0023` maxDD `-0.6911`
- `market_context_high->metal_4h` score `-0.8139` n `109` status `ready` deltaP `2.7453` edge `0.0031` maxDD `-1.7265`
- `market_context_high->commodity_4h` score `-0.9829` n `109` status `ready` deltaP `5.2263` edge `-0.0158` maxDD `-0.4094`
- `market_context_high->index_1h` score `-1.1809` n `110` status `ready` deltaP `-6.2139` edge `-0.0061` maxDD `-0.4036`
- `market_context_high->fx_4h` score `-1.2213` n `109` status `ready` deltaP `3.8264` edge `0.0` maxDD `-0.516`
- `market_context_high->index_4h` score `-1.342` n `109` status `ready` deltaP `-9.4666` edge `-0.0052` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-1.8502` n `110` status `ready` deltaP `-4.2461` edge `-0.0718` maxDD `-6.9679`
- `market_context_high->commodity_24h` score `-2.476` n `103` status `ready` deltaP `-6.4017` edge `-0.1749` maxDD `-2.3222`
- `market_context_high->equity_4h` score `-3.0383` n `109` status `ready` deltaP `-13.9013` edge `-0.1` maxDD `-7.748`
- `market_context_high->equity_1h` score `-3.3172` n `110` status `ready` deltaP `-12.9831` edge `-0.0671` maxDD `-4.4893`
- `market_context_high->crypto_major_1h` score `-3.5103` n `110` status `ready` deltaP `-7.1121` edge `-0.087` maxDD `-7.9821`
- `market_context_high->fx_24h` score `-3.6222` n `103` status `ready` deltaP `1.4832` edge `-0.0092` maxDD `-5.5361`
- `market_context_high->crypto_alt_4h` score `-3.9798` n `109` status `ready` deltaP `-2.7509` edge `-0.1842` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.3814` n `103` status `ready` deltaP `-20.6564` edge `-0.0753` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-5.9958` n `109` status `ready` deltaP `1.0796` edge `-0.165` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-18.6768` n `103` status `ready` deltaP `-25.2343` edge `-0.8534` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-21.3529` n `103` status `ready` deltaP `-20.2754` edge `-1.2449` maxDD `-89.9319`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

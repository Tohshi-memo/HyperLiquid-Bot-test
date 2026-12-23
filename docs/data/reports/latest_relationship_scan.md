# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T05:22:47.734483+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10084`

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

- `market_context_high->metal_24h` score `-0.2188` n `109` status `ready` deltaP `7.701` edge `0.0299` maxDD `-2.9576`
- `market_context_high->fx_1h` score `-0.4386` n `123` status `ready` deltaP `1.5396` edge `-0.0023` maxDD `-0.5612`
- `market_context_high->commodity_1h` score `-0.7475` n `123` status `ready` deltaP `-4.7709` edge `-0.0085` maxDD `-1.1093`
- `market_context_high->commodity_4h` score `-0.8247` n `121` status `ready` deltaP `2.9732` edge `-0.0164` maxDD `-1.066`
- `market_context_high->metal_1h` score `-1.1993` n `123` status `ready` deltaP `-1.968` edge `-0.0052` maxDD `-1.1966`
- `market_context_high->fx_4h` score `-1.2352` n `121` status `ready` deltaP `3.8714` edge `0.0008` maxDD `-0.6965`
- `market_context_high->index_4h` score `-1.521` n `121` status `ready` deltaP `-11.4695` edge `-0.0117` maxDD `-0.8805`
- `market_context_high->index_1h` score `-1.9073` n `123` status `ready` deltaP `-11.5744` edge `-0.0112` maxDD `-0.9799`
- `market_context_high->metal_4h` score `-2.1563` n `121` status `ready` deltaP `-3.4141` edge `-0.0189` maxDD `-2.7091`
- `market_context_high->commodity_24h` score `-2.9469` n `109` status `ready` deltaP `-4.1571` edge `-0.118` maxDD `-2.3222`
- `market_context_high->crypto_alt_1h` score `-3.3573` n `123` status `ready` deltaP `-8.7508` edge `-0.1245` maxDD `-13.8071`
- `market_context_high->index_24h` score `-3.6604` n `109` status `ready` deltaP `-15.289` edge `-0.051` maxDD `-1.5022`
- `market_context_high->equity_4h` score `-3.7797` n `121` status `ready` deltaP `-14.7513` edge `-0.134` maxDD `-12.179`
- `market_context_high->fx_24h` score `-3.988` n `109` status `ready` deltaP `-2.4146` edge `-0.0137` maxDD `-5.5361`
- `market_context_high->equity_1h` score `-5.0757` n `123` status `ready` deltaP `-17.9056` edge `-0.1082` maxDD `-10.2987`
- `market_context_high->crypto_major_1h` score `-6.4682` n `123` status `ready` deltaP `-11.5744` edge `-0.1529` maxDD `-15.7166`
- `market_context_high->crypto_alt_4h` score `-7.0519` n `121` status `ready` deltaP `-3.326` edge `-0.2257` maxDD `-21.1829`
- `market_context_high->crypto_major_4h` score `-7.1336` n `121` status `ready` deltaP `-0.6778` edge `-0.2481` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-15.0705` n `109` status `ready` deltaP `-19.3059` edge `-0.5924` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-24.5479` n `109` status `ready` deltaP `-26.072` edge `-1.5649` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T04:07:41.843720+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `9398`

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

- `market_context_high->metal_24h` score `-0.3206` n `109` status `ready` deltaP `6.833` edge `0.0272` maxDD `-2.9576`
- `market_context_high->fx_1h` score `-0.4386` n `123` status `ready` deltaP `1.5396` edge `-0.0023` maxDD `-0.5612`
- `market_context_high->commodity_1h` score `-0.739` n `123` status `ready` deltaP `-4.6212` edge `-0.0084` maxDD `-1.1093`
- `market_context_high->commodity_4h` score `-0.933` n `116` status `ready` deltaP `5.3143` edge `-0.0113` maxDD `-0.4833`
- `market_context_high->fx_4h` score `-1.0036` n `116` status `ready` deltaP `6.1869` edge `0.0024` maxDD `-0.516`
- `market_context_high->metal_1h` score `-1.2449` n `123` status `ready` deltaP `-2.4171` edge `-0.006` maxDD `-1.1966`
- `market_context_high->index_4h` score `-1.3633` n `116` status `ready` deltaP `-9.5459` edge `-0.0074` maxDD `-0.6326`
- `market_context_high->metal_4h` score `-1.7607` n `116` status `ready` deltaP `-1.5717` edge `-0.0105` maxDD `-1.7265`
- `market_context_high->index_1h` score `-1.8702` n `123` status `ready` deltaP `-11.1253` edge `-0.0111` maxDD `-0.9799`
- `market_context_high->commodity_24h` score `-2.9973` n `109` status `ready` deltaP `-4.1571` edge `-0.1222` maxDD `-2.3222`
- `market_context_high->equity_4h` score `-3.1058` n `116` status `ready` deltaP `-13.8036` edge `-0.1061` maxDD `-8.0047`
- `market_context_high->crypto_alt_1h` score `-3.316` n `123` status `ready` deltaP `-8.3017` edge `-0.1222` maxDD `-13.8071`
- `market_context_high->index_24h` score `-3.7611` n `109` status `ready` deltaP `-16.157` edge `-0.0536` maxDD `-1.5022`
- `market_context_high->fx_24h` score `-3.9609` n `109` status `ready` deltaP `-2.241` edge `-0.0126` maxDD `-5.5361`
- `market_context_high->crypto_major_4h` score `-4.2448` n `116` status `ready` deltaP `1.5664` edge `-0.2128` maxDD `-20.6814`
- `market_context_high->equity_1h` score `-5.0936` n `123` status `ready` deltaP `-18.0553` edge `-0.1087` maxDD `-10.2987`
- `market_context_high->crypto_alt_4h` score `-6.2064` n `116` status `ready` deltaP `-1.3667` edge `-0.1994` maxDD `-18.6948`
- `market_context_high->crypto_major_1h` score `-6.491` n `123` status `ready` deltaP `-11.8738` edge `-0.1528` maxDD `-15.7166`
- `market_context_high->equity_24h` score `-15.6224` n `109` status `ready` deltaP `-20.1739` edge `-0.6326` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-24.4488` n `109` status `ready` deltaP `-26.072` edge `-1.5522` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

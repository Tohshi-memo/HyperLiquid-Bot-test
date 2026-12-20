# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T16:52:30.578217+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10262`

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

- `market_context_high->commodity_24h` score `3.4477` n `32` status `ready` deltaP `33.6806` edge `0.1059` maxDD `-1.45`
- `market_context_high->fx_24h` score `0.722` n `32` status `ready` deltaP `23.0903` edge `-0.0191` maxDD `-1.048`
- `market_context_high->commodity_1h` score `-0.2163` n `100` status `ready` deltaP `1.6527` edge `0.0072` maxDD `-0.3427`
- `market_context_high->commodity_4h` score `-0.2482` n `100` status `ready` deltaP `8.1037` edge `0.0151` maxDD `-0.4094`
- `market_context_high->fx_1h` score `-0.6908` n `100` status `ready` deltaP `-1.6467` edge `-0.0039` maxDD `-0.415`
- `market_context_high->metal_24h` score `-0.7412` n `32` status `ready` deltaP `-14.0625` edge `0.0754` maxDD `-2.1341`
- `market_context_high->fx_4h` score `-0.8459` n `100` status `ready` deltaP `3.2744` edge `-0.003` maxDD `-0.516`
- `market_context_high->metal_1h` score `-0.9564` n `100` status `ready` deltaP `-0.1497` edge `-0.0034` maxDD `-0.6911`
- `market_context_high->crypto_alt_1h` score `-1.3453` n `100` status `ready` deltaP `-2.0` edge `-0.0568` maxDD `-4.8541`
- `market_context_high->index_4h` score `-1.3824` n `100` status `ready` deltaP `-10.2866` edge `-0.0056` maxDD `-0.5779`
- `market_context_high->index_24h` score `-1.4029` n `32` status `ready` deltaP `-15.4514` edge `0.0114` maxDD `-0.7263`
- `market_context_high->index_1h` score `-1.6184` n `100` status `ready` deltaP `-11.6467` edge `-0.0066` maxDD `-0.3834`
- `market_context_high->metal_4h` score `-1.9753` n `100` status `ready` deltaP `-4.9146` edge `-0.0061` maxDD `-1.7265`
- `market_context_high->crypto_major_1h` score `-2.5308` n `100` status `ready` deltaP `-2.8982` edge `-0.061` maxDD `-7.1131`
- `market_context_high->equity_1h` score `-3.2466` n `100` status `ready` deltaP `-14.4431` edge `-0.0657` maxDD `-3.3514`
- `market_context_high->equity_4h` score `-3.3707` n `100` status `ready` deltaP `-16.3537` edge `-0.1184` maxDD `-8.3768`
- `market_context_high->crypto_alt_4h` score `-4.2189` n `100` status `ready` deltaP `-5.6768` edge `-0.2003` maxDD `-18.2189`
- `market_context_high->equity_24h` score `-5.511` n `32` status `ready` deltaP `-23.7847` edge `-0.3373` maxDD `-10.521`
- `market_context_high->crypto_major_24h` score `-5.6987` n `32` status `ready` deltaP `-11.4583` edge `-0.3817` maxDD `-17.8015`
- `market_context_high->crypto_major_4h` score `-5.8551` n `100` status `ready` deltaP `1.7134` edge `-0.1575` maxDD `-20.6814`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

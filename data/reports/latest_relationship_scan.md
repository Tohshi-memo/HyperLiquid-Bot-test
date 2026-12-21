# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-21T00:37:31.559957+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `9372`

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

- `market_context_high->commodity_24h` score `0.4662` n `63` status `ready` deltaP `17.3587` edge `0.008` maxDD `-1.45`
- `market_context_high->commodity_4h` score `-0.0451` n `100` status `ready` deltaP `11.3049` edge `0.0198` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.2732` n `103` status `ready` deltaP `0.7078` edge `0.0062` maxDD `-0.3427`
- `market_context_high->metal_1h` score `-0.5988` n `103` status `ready` deltaP `0.0363` edge `-0.0017` maxDD `-0.6911`
- `market_context_high->fx_1h` score `-0.705` n `103` status `ready` deltaP `-1.7557` edge `-0.004` maxDD `-0.4438`
- `market_context_high->fx_24h` score `-0.8595` n `63` status `ready` deltaP `4.9762` edge `-0.0227` maxDD `-1.2345`
- `market_context_high->fx_4h` score `-0.868` n `100` status `ready` deltaP `2.9695` edge `-0.0038` maxDD `-0.516`
- `market_context_high->index_4h` score `-1.3745` n `100` status `ready` deltaP `-10.1341` edge `-0.0056` maxDD `-0.5779`
- `market_context_high->index_1h` score `-1.5054` n `103` status `ready` deltaP `-10.2712` edge `-0.0061` maxDD `-0.4036`
- `market_context_high->crypto_alt_1h` score `-1.7012` n `103` status `ready` deltaP `-3.0987` edge `-0.0676` maxDD `-6.388`
- `market_context_high->metal_24h` score `-1.9027` n `63` status `ready` deltaP `-12.4238` edge `0.0154` maxDD `-2.2908`
- `market_context_high->metal_4h` score `-2.1523` n `100` status `ready` deltaP `-6.2866` edge `-0.0117` maxDD `-1.7265`
- `market_context_high->crypto_major_1h` score `-2.7543` n `103` status `ready` deltaP `-3.9969` edge `-0.0723` maxDD `-7.1131`
- `market_context_high->index_24h` score `-3.0644` n `63` status `ready` deltaP `-29.5903` edge `-0.0478` maxDD `-1.1571`
- `market_context_high->equity_1h` score `-3.2291` n `103` status `ready` deltaP `-13.787` edge `-0.0654` maxDD `-3.609`
- `market_context_high->equity_4h` score `-3.494` n `100` status `ready` deltaP `-17.4207` edge `-0.1271` maxDD `-8.3768`
- `market_context_high->crypto_alt_4h` score `-3.9867` n `100` status `ready` deltaP `-5.0671` edge `-0.1746` maxDD `-18.2189`
- `market_context_high->crypto_major_4h` score `-5.8693` n `100` status `ready` deltaP `0.9512` edge `-0.1536` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-10.1415` n `63` status `ready` deltaP `-9.8287` edge `-0.752` maxDD `-33.2799`
- `market_context_high->equity_24h` score `-13.6188` n `63` status `ready` deltaP `-43.552` edge `-0.9822` maxDD `-21.2098`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

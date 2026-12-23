# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T23:07:29.618231+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10128`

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

- `market_context_high->metal_24h` score `-0.1771` n `108` status `ready` deltaP `5.7871` edge `0.0465` maxDD `-3.6233`
- `market_context_high->fx_1h` score `-0.3459` n `141` status `ready` deltaP `2.3007` edge `-0.0014` maxDD `-0.421`
- `market_context_high->metal_1h` score `-0.4947` n `141` status `ready` deltaP `2.6245` edge `0.0007` maxDD `-1.1966`
- `market_context_high->commodity_4h` score `-0.6713` n `130` status `ready` deltaP `6.7495` edge `-0.0103` maxDD `-1.9944`
- `market_context_high->index_1h` score `-0.7376` n `141` status `ready` deltaP `-2.2221` edge `-0.0049` maxDD `-0.9877`
- `market_context_high->metal_4h` score `-1.1031` n `130` status `ready` deltaP `-0.5956` edge `-0.0035` maxDD `-2.3824`
- `market_context_high->fx_4h` score `-1.3838` n `130` status `ready` deltaP `2.1483` edge `0.0017` maxDD `-0.8401`
- `market_context_high->commodity_1h` score `-1.923` n `141` status `ready` deltaP `-5.6111` edge `-0.0158` maxDD `-2.2299`
- `market_context_high->index_4h` score `-1.935` n `130` status `ready` deltaP `-8.0934` edge `0.0004` maxDD `-0.9491`
- `market_context_high->index_24h` score `-2.1889` n `108` status `ready` deltaP `-14.5834` edge `-0.0313` maxDD `-1.5022`
- `market_context_high->commodity_24h` score `-2.5264` n `108` status `ready` deltaP `0.6945` edge `-0.0787` maxDD `-5.2506`
- `market_context_high->crypto_major_4h` score `-3.4292` n `130` status `ready` deltaP `3.2716` edge `-0.1541` maxDD `-17.9215`
- `market_context_high->equity_1h` score `-3.6699` n `141` status `ready` deltaP `-8.053` edge `-0.0557` maxDD `-10.3815`
- `market_context_high->fx_24h` score `-4.0148` n `108` status `ready` deltaP `-3.125` edge `-0.0193` maxDD `-4.8882`
- `market_context_high->equity_4h` score `-4.4002` n `130` status `ready` deltaP `-11.6416` edge `-0.031` maxDD `-12.646`
- `market_context_high->crypto_alt_1h` score `-4.985` n `141` status `ready` deltaP `-7.1155` edge `-0.1012` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-6.1366` n `141` status `ready` deltaP `-8.8334` edge `-0.1296` maxDD `-16.1646`
- `market_context_high->crypto_alt_4h` score `-6.3041` n `130` status `ready` deltaP `-0.7692` edge `-0.1688` maxDD `-22.1134`
- `market_context_high->equity_24h` score `-7.5568` n `108` status `ready` deltaP `-15.3935` edge `-0.335` maxDD `-23.1622`
- `market_context_high->crypto_major_24h` score `-36.0001` n `108` status `ready` deltaP `-25.0579` edge `-1.4245` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

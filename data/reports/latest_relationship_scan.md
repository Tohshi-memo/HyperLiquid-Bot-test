# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T22:22:26.689677+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8687`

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

- `market_context_high->fx_1h` score `-0.4033` n `115` status `ready` deltaP `1.9318` edge `-0.0029` maxDD `-0.4869`
- `market_context_high->metal_24h` score `-0.4821` n `109` status `ready` deltaP `5.4441` edge `0.023` maxDD `-2.9576`
- `market_context_high->commodity_1h` score `-0.5917` n `115` status `ready` deltaP `-2.8013` edge `-0.0069` maxDD `-0.6889`
- `market_context_high->fx_4h` score `-1.0596` n `115` status `ready` deltaP `5.6071` edge `0.0016` maxDD `-0.516`
- `market_context_high->commodity_4h` score `-1.1238` n `115` status `ready` deltaP `3.705` edge `-0.0174` maxDD `-0.4094`
- `market_context_high->metal_1h` score `-1.2129` n `115` status `ready` deltaP `-2.2025` edge `-0.0071` maxDD `-1.0103`
- `market_context_high->index_1h` score `-1.4267` n `115` status `ready` deltaP `-8.8597` edge `-0.0083` maxDD `-0.4556`
- `market_context_high->metal_4h` score `-1.6291` n `115` status `ready` deltaP `-0.5421` edge `-0.0064` maxDD `-1.7265`
- `market_context_high->index_4h` score `-2.1741` n `115` status `ready` deltaP `-10.0557` edge `-0.0104` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-2.5244` n `115` status `ready` deltaP `-7.1205` edge `-0.1095` maxDD `-9.3332`
- `market_context_high->commodity_24h` score `-3.1269` n `109` status `ready` deltaP `-4.1571` edge `-0.133` maxDD `-2.3222`
- `market_context_high->equity_4h` score `-3.3382` n `115` status `ready` deltaP `-14.3585` edge `-0.1354` maxDD `-7.748`
- `market_context_high->fx_24h` score `-3.5821` n `109` status `ready` deltaP `1.5784` edge `-0.0065` maxDD `-5.5361`
- `market_context_high->crypto_major_4h` score `-4.0787` n `115` status `ready` deltaP `1.5814` edge `-0.1916` maxDD `-20.6814`
- `market_context_high->equity_1h` score `-4.0966` n `115` status `ready` deltaP `-15.8097` edge `-0.091` maxDD `-6.2655`
- `market_context_high->index_24h` score `-4.3505` n `109` status `ready` deltaP `-20.1501` edge `-0.0761` maxDD `-1.5022`
- `market_context_high->crypto_major_1h` score `-4.7884` n `115` status `ready` deltaP `-10.0573` edge `-0.1276` maxDD `-10.0172`
- `market_context_high->crypto_alt_4h` score `-6.2361` n `115` status `ready` deltaP `-2.1739` edge `-0.1965` maxDD `-18.6948`
- `market_context_high->equity_24h` score `-18.8578` n `109` status `ready` deltaP `-24.167` edge `-0.8756` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-23.2488` n `109` status `ready` deltaP `-23.815` edge `-1.4134` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

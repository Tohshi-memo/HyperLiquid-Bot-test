# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T20:08:01.245784+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8690`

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

- `market_context_high->fx_1h` score `-0.438` n `115` status `ready` deltaP `1.4827` edge `-0.0028` maxDD `-0.4869`
- `market_context_high->metal_24h` score `-0.4389` n `109` status `ready` deltaP `5.4441` edge `0.0266` maxDD `-2.9576`
- `market_context_high->commodity_1h` score `-0.6267` n `115` status `ready` deltaP `-3.4001` edge `-0.0074` maxDD `-0.6889`
- `market_context_high->commodity_4h` score `-1.0706` n `113` status `ready` deltaP `4.3249` edge `-0.0171` maxDD `-0.4094`
- `market_context_high->metal_1h` score `-1.1123` n `115` status `ready` deltaP `-1.1546` edge `-0.0057` maxDD `-1.0103`
- `market_context_high->fx_4h` score `-1.121` n `113` status `ready` deltaP `4.99` edge `0.0006` maxDD `-0.516`
- `market_context_high->index_1h` score `-1.3285` n `115` status `ready` deltaP `-7.8118` edge `-0.0071` maxDD `-0.4556`
- `market_context_high->index_4h` score `-1.3665` n `113` status `ready` deltaP `-9.6225` edge `-0.0073` maxDD `-0.6326`
- `market_context_high->metal_4h` score `-1.4854` n `113` status `ready` deltaP `0.6543` edge `-0.0024` maxDD `-1.7265`
- `market_context_high->crypto_alt_1h` score `-2.2632` n `115` status `ready` deltaP `-5.9229` edge `-0.084` maxDD `-9.3332`
- `market_context_high->equity_4h` score `-3.1262` n `113` status `ready` deltaP `-14.0176` edge `-0.1105` maxDD `-7.748`
- `market_context_high->commodity_24h` score `-3.1509` n `109` status `ready` deltaP `-4.1571` edge `-0.135` maxDD `-2.3222`
- `market_context_high->fx_24h` score `-3.4355` n `109` status `ready` deltaP `3.1409` edge `-0.0047` maxDD `-5.5361`
- `market_context_high->equity_1h` score `-3.9096` n `115` status `ready` deltaP `-14.7618` edge `-0.0824` maxDD `-6.2655`
- `market_context_high->crypto_major_1h` score `-4.2702` n `115` status `ready` deltaP `-8.71` edge `-0.0934` maxDD `-10.0172`
- `market_context_high->index_24h` score `-4.5595` n `109` status `ready` deltaP `-21.7126` edge `-0.0831` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-5.5404` n `113` status `ready` deltaP `2.153` edge `-0.1342` maxDD `-20.6814`
- `market_context_high->crypto_alt_4h` score `-5.8018` n `113` status `ready` deltaP `-1.7253` edge `-0.1633` maxDD `-18.6948`
- `market_context_high->equity_24h` score `-19.8444` n `109` status `ready` deltaP `-25.7295` edge `-0.9474` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-22.3018` n `109` status `ready` deltaP `-22.2525` edge `-1.3024` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

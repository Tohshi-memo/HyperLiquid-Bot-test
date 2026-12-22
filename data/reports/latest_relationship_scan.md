# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T19:22:55.227788+00:00`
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

- `market_context_high->fx_1h` score `-0.4141` n `115` status `ready` deltaP `1.7821` edge `-0.0028` maxDD `-0.4869`
- `market_context_high->metal_24h` score `-0.4149` n `109` status `ready` deltaP `5.4441` edge `0.0286` maxDD `-2.9576`
- `market_context_high->commodity_1h` score `-0.629` n `115` status `ready` deltaP `-3.4001` edge `-0.0077` maxDD `-0.6889`
- `market_context_high->metal_4h` score `-0.8692` n `110` status `ready` deltaP `1.9817` edge `0.0011` maxDD `-1.7265`
- `market_context_high->commodity_4h` score `-0.9504` n `110` status `ready` deltaP `5.5571` edge `-0.0153` maxDD `-0.4094`
- `market_context_high->metal_1h` score `-1.0979` n `115` status `ready` deltaP `-1.0049` edge `-0.0055` maxDD `-1.0103`
- `market_context_high->fx_4h` score `-1.1216` n `110` status `ready` deltaP `4.9972` edge `0.0005` maxDD `-0.516`
- `market_context_high->index_1h` score `-1.3548` n `115` status `ready` deltaP `-8.1112` edge `-0.0073` maxDD `-0.4556`
- `market_context_high->index_4h` score `-1.4177` n `110` status `ready` deltaP `-10.6374` edge `-0.0071` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-2.2686` n `115` status `ready` deltaP `-5.9229` edge `-0.0847` maxDD `-9.3332`
- `market_context_high->equity_4h` score `-3.1168` n `110` status `ready` deltaP `-14.4207` edge `-0.1066` maxDD `-7.748`
- `market_context_high->commodity_24h` score `-3.1557` n `109` status `ready` deltaP `-4.1571` edge `-0.1354` maxDD `-2.3222`
- `market_context_high->fx_24h` score `-3.3855` n `109` status `ready` deltaP `3.6617` edge `-0.004` maxDD `-5.5361`
- `market_context_high->crypto_alt_4h` score `-3.7484` n `110` status `ready` deltaP `-1.6602` edge `-0.1618` maxDD `-18.6158`
- `market_context_high->equity_1h` score `-3.9239` n `115` status `ready` deltaP `-14.9115` edge `-0.0826` maxDD `-6.2655`
- `market_context_high->crypto_major_1h` score `-4.2654` n `115` status `ready` deltaP `-8.71` edge `-0.093` maxDD `-10.0172`
- `market_context_high->index_24h` score `-4.624` n `109` status `ready` deltaP `-22.2334` edge `-0.085` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-5.5395` n `110` status `ready` deltaP `2.8687` edge `-0.1389` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-20.1309` n `109` status `ready` deltaP `-26.2503` edge `-0.9678` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-22.1257` n `109` status `ready` deltaP `-21.7317` edge `-1.2833` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

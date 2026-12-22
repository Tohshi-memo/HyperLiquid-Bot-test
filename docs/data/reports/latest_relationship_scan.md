# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T21:08:21.224378+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8669`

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

- `market_context_high->fx_1h` score `-0.4021` n `115` status `ready` deltaP `1.9318` edge `-0.0028` maxDD `-0.4869`
- `market_context_high->metal_24h` score `-0.4641` n `109` status `ready` deltaP `5.4441` edge `0.0245` maxDD `-2.9576`
- `market_context_high->commodity_1h` score `-0.6181` n `115` status `ready` deltaP `-3.2504` edge `-0.0073` maxDD `-0.6889`
- `market_context_high->fx_4h` score `-1.0936` n `115` status `ready` deltaP `5.3022` edge `0.0008` maxDD `-0.516`
- `market_context_high->metal_1h` score `-1.1435` n `115` status `ready` deltaP `-1.454` edge `-0.0063` maxDD `-1.0103`
- `market_context_high->commodity_4h` score `-1.153` n `115` status `ready` deltaP `3.4001` edge `-0.0178` maxDD `-0.4094`
- `market_context_high->index_1h` score `-1.3596` n `115` status `ready` deltaP `-8.1112` edge `-0.0077` maxDD `-0.4556`
- `market_context_high->metal_4h` score `-1.5382` n `115` status `ready` deltaP `0.2201` edge `-0.0039` maxDD `-1.7265`
- `market_context_high->index_4h` score `-2.0892` n `115` status `ready` deltaP `-9.2935` edge `-0.0084` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-2.3832` n `115` status `ready` deltaP `-6.5217` edge `-0.0954` maxDD `-9.3332`
- `market_context_high->commodity_24h` score `-3.1437` n `109` status `ready` deltaP `-4.1571` edge `-0.1344` maxDD `-2.3222`
- `market_context_high->equity_4h` score `-3.1605` n `115` status `ready` deltaP `-13.5963` edge `-0.1177` maxDD `-7.748`
- `market_context_high->fx_24h` score `-3.5019` n `109` status `ready` deltaP `2.4465` edge `-0.0056` maxDD `-5.5361`
- `market_context_high->crypto_major_4h` score `-3.5905` n `115` status `ready` deltaP `2.3436` edge `-0.1341` maxDD `-20.6814`
- `market_context_high->equity_1h` score `-3.9671` n `115` status `ready` deltaP `-15.0612` edge `-0.0852` maxDD `-6.2655`
- `market_context_high->index_24h` score `-4.4716` n `109` status `ready` deltaP `-21.0181` edge `-0.0804` maxDD `-1.5022`
- `market_context_high->crypto_major_1h` score `-4.5005` n `115` status `ready` deltaP `-9.3088` edge `-0.1086` maxDD `-10.0172`
- `market_context_high->crypto_alt_4h` score `-5.7108` n `115` status `ready` deltaP `-1.4117` edge `-0.1578` maxDD `-18.6948`
- `market_context_high->equity_24h` score `-19.4252` n `109` status `ready` deltaP `-25.035` edge `-0.9171` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-22.6717` n `109` status `ready` deltaP `-22.947` edge `-1.3452` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

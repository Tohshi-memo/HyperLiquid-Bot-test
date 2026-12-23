# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T07:22:26.534315+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10072`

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

- `market_context_high->metal_24h` score `-0.0639` n `109` status `ready` deltaP `8.9163` edge `0.0347` maxDD `-2.9576`
- `market_context_high->fx_1h` score `-0.4518` n `123` status `ready` deltaP `1.3899` edge `-0.0024` maxDD `-0.5612`
- `market_context_high->commodity_1h` score `-0.7164` n `123` status `ready` deltaP `-4.3218` edge `-0.0075` maxDD `-1.1093`
- `market_context_high->commodity_4h` score `-0.8843` n `123` status `ready` deltaP `2.3374` edge `-0.0172` maxDD `-1.2732`
- `market_context_high->metal_1h` score `-1.2353` n `123` status `ready` deltaP `-2.2674` edge `-0.0062` maxDD `-1.1966`
- `market_context_high->fx_4h` score `-1.263` n `123` status `ready` deltaP `3.6077` edge `0.001` maxDD `-0.7573`
- `market_context_high->index_4h` score `-1.563` n `123` status `ready` deltaP `-12.0427` edge `-0.0124` maxDD `-0.9491`
- `market_context_high->index_1h` score `-1.9229` n `123` status `ready` deltaP `-11.7241` edge `-0.0115` maxDD `-0.9799`
- `market_context_high->metal_4h` score `-2.3093` n `123` status `ready` deltaP `-4.1666` edge `-0.0222` maxDD `-3.0638`
- `market_context_high->commodity_24h` score `-2.8317` n `109` status `ready` deltaP `-4.1571` edge `-0.1084` maxDD `-2.3222`
- `market_context_high->crypto_alt_1h` score `-3.4298` n `123` status `ready` deltaP `-9.4993` edge `-0.1288` maxDD `-13.8071`
- `market_context_high->index_24h` score `-3.5104` n `109` status `ready` deltaP `-14.0737` edge `-0.0466` maxDD `-1.5022`
- `market_context_high->equity_4h` score `-3.9184` n `123` status `ready` deltaP `-15.2439` edge `-0.1391` maxDD `-12.931`
- `market_context_high->fx_24h` score `-4.0675` n `109` status `ready` deltaP `-3.1091` edge `-0.0157` maxDD `-5.5361`
- `market_context_high->equity_1h` score `-5.0841` n `123` status `ready` deltaP `-17.9056` edge `-0.1089` maxDD `-10.2987`
- `market_context_high->crypto_major_1h` score `-6.6013` n `123` status `ready` deltaP `-12.1732` edge `-0.16` maxDD `-15.7166`
- `market_context_high->crypto_alt_4h` score `-7.4584` n `123` status `ready` deltaP `-4.5224` edge `-0.24` maxDD `-22.1109`
- `market_context_high->crypto_major_4h` score `-7.4851` n `123` status `ready` deltaP `-1.9817` edge `-0.2687` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-14.2646` n `109` status `ready` deltaP `-17.917` edge `-0.5345` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-24.8786` n `109` status `ready` deltaP `-26.072` edge `-1.6073` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

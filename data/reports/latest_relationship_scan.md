# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T08:55:10.176952+00:00`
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

- `market_context_high->metal_24h` score `-0.0291` n `109` status `ready` deltaP `8.9163` edge `0.0376` maxDD `-2.9576`
- `market_context_high->fx_1h` score `-0.453` n `123` status `ready` deltaP `1.3899` edge `-0.0025` maxDD `-0.5612`
- `market_context_high->commodity_1h` score `-0.7024` n `123` status `ready` deltaP `-4.1721` edge `-0.0067` maxDD `-1.1093`
- `market_context_high->commodity_4h` score `-0.8299` n `123` status `ready` deltaP `2.9472` edge `-0.0143` maxDD `-1.2732`
- `market_context_high->metal_1h` score `-1.2988` n `123` status `ready` deltaP `-2.8662` edge `-0.0075` maxDD `-1.1966`
- `market_context_high->fx_4h` score `-1.3154` n `123` status `ready` deltaP `2.9979` edge `0.0007` maxDD `-0.7573`
- `market_context_high->index_4h` score `-1.582` n `123` status `ready` deltaP `-12.3476` edge `-0.0128` maxDD `-0.9491`
- `market_context_high->index_1h` score `-1.9014` n `123` status `ready` deltaP `-11.4247` edge `-0.0117` maxDD `-0.9799`
- `market_context_high->metal_4h` score `-2.4257` n `123` status `ready` deltaP `-5.0813` edge `-0.0258` maxDD `-3.0638`
- `market_context_high->commodity_24h` score `-2.6423` n `109` status `ready` deltaP `-3.289` edge `-0.0984` maxDD `-2.3222`
- `market_context_high->crypto_alt_1h` score `-3.4672` n `123` status `ready` deltaP `-9.9484` edge `-0.1306` maxDD `-13.8071`
- `market_context_high->index_24h` score `-3.4768` n `109` status `ready` deltaP `-14.0737` edge `-0.0438` maxDD `-1.5022`
- `market_context_high->equity_4h` score `-3.9884` n `123` status `ready` deltaP `-15.8536` edge `-0.144` maxDD `-12.931`
- `market_context_high->fx_24h` score `-4.1145` n `109` status `ready` deltaP `-3.4563` edge `-0.0173` maxDD `-5.5361`
- `market_context_high->equity_1h` score `-5.0805` n `123` status `ready` deltaP `-17.6062` edge `-0.1106` maxDD `-10.2987`
- `market_context_high->crypto_major_1h` score `-6.5893` n `123` status `ready` deltaP `-12.1732` edge `-0.159` maxDD `-15.7166`
- `market_context_high->crypto_alt_4h` score `-7.618` n `123` status `ready` deltaP `-5.437` edge `-0.2472` maxDD `-22.1109`
- `market_context_high->crypto_major_4h` score `-7.6603` n `123` status `ready` deltaP `-2.8964` edge `-0.2772` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-13.7469` n `109` status `ready` deltaP `-16.8753` edge `-0.4983` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-25.0245` n `109` status `ready` deltaP `-26.072` edge `-1.626` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

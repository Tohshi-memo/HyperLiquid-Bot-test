# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-24T05:37:34.393339+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10687`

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

- `market_context_high->metal_24h` score `0.1381` n `116` status `ready` deltaP `9.5546` edge `0.0618` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.3893` n `145` status `ready` deltaP `4.3062` edge `0.003` maxDD `-1.1966`
- `market_context_high->fx_1h` score `-0.6369` n `145` status `ready` deltaP `0.1631` edge `-0.0023` maxDD `-0.4826`
- `market_context_high->index_1h` score `-0.7062` n `145` status `ready` deltaP `-1.7241` edge `-0.0042` maxDD `-0.9877`
- `market_context_high->metal_4h` score `-1.0309` n `141` status `ready` deltaP `-0.0033` edge `0.0018` maxDD `-2.3824`
- `market_context_high->commodity_4h` score `-1.125` n `141` status `ready` deltaP `5.4845` edge `-0.0063` maxDD `-2.2545`
- `market_context_high->commodity_1h` score `-1.7084` n `145` status `ready` deltaP `-3.4989` edge `-0.012` maxDD `-2.2299`
- `market_context_high->index_4h` score `-1.7219` n `141` status `ready` deltaP `-5.7894` edge `0.0028` maxDD `-0.9491`
- `market_context_high->index_24h` score `-1.8953` n `116` status `ready` deltaP `-10.7519` edge `-0.0192` maxDD `-1.5022`
- `market_context_high->fx_4h` score `-1.9067` n `141` status `ready` deltaP `-3.4498` edge `-0.0016` maxDD `-1.0771`
- `market_context_high->crypto_major_4h` score `-2.8761` n `141` status `ready` deltaP `5.7635` edge `-0.0998` maxDD `-17.9215`
- `market_context_high->crypto_alt_4h` score `-3.2564` n `141` status `ready` deltaP `4.1591` edge `-0.0938` maxDD `-22.1134`
- `market_context_high->equity_1h` score `-3.4306` n `145` status `ready` deltaP `-6.4877` edge `-0.0462` maxDD `-10.3815`
- `market_context_high->commodity_24h` score `-3.6229` n `116` status `ready` deltaP `-0.1856` edge `-0.0906` maxDD `-11.1392`
- `market_context_high->equity_4h` score `-3.7447` n `141` status `ready` deltaP `-8.3679` edge `0.0018` maxDD `-12.646`
- `market_context_high->fx_24h` score `-4.3804` n `116` status `ready` deltaP `-5.789` edge `-0.0246` maxDD `-5.4803`
- `market_context_high->crypto_alt_1h` score `-4.5644` n `145` status `ready` deltaP `-4.7233` edge `-0.0821` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-5.751` n `145` status `ready` deltaP `-6.9688` edge `-0.1099` maxDD `-16.1646`
- `market_context_high->equity_24h` score `-6.3769` n `116` status `ready` deltaP `-11.2428` edge `-0.2114` maxDD `-23.1622`
- `market_context_high->crypto_major_24h` score `-34.5342` n `116` status `ready` deltaP `-22.7251` edge `-1.3179` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-24T08:52:39.830471+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10547`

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

- `market_context_high->metal_24h` score `-0.0756` n `116` status `ready` deltaP `8.3393` edge `0.0425` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.3932` n `145` status `ready` deltaP `4.3062` edge `0.0025` maxDD `-1.1966`
- `market_context_high->index_1h` score `-0.6712` n `145` status `ready` deltaP `-1.1253` edge `-0.0037` maxDD `-0.9877`
- `market_context_high->fx_1h` score `-0.6741` n `145` status `ready` deltaP `-0.286` edge `-0.0024` maxDD `-0.4826`
- `market_context_high->metal_4h` score `-0.9887` n `145` status `ready` deltaP `0.5845` edge `0.0033` maxDD `-2.3824`
- `market_context_high->commodity_4h` score `-1.2558` n `145` status `ready` deltaP `4.9906` edge `-0.007` maxDD `-2.8067`
- `market_context_high->index_4h` score `-1.5916` n `145` status `ready` deltaP `-4.4607` edge `0.0048` maxDD `-0.9491`
- `market_context_high->commodity_1h` score `-1.6916` n `145` status `ready` deltaP `-3.3492` edge `-0.0116` maxDD `-2.2299`
- `market_context_high->fx_4h` score `-1.7771` n `145` status `ready` deltaP `-1.9491` edge `-0.0008` maxDD `-1.0771`
- `market_context_high->index_24h` score `-1.8828` n `116` status `ready` deltaP `-10.7519` edge `-0.0176` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-2.5942` n `145` status `ready` deltaP `6.8787` edge `-0.0711` maxDD `-17.9215`
- `market_context_high->crypto_alt_4h` score `-2.9519` n `145` status `ready` deltaP `5.4699` edge `-0.0635` maxDD `-22.1134`
- `market_context_high->equity_4h` score `-3.3619` n `145` status `ready` deltaP `-6.6894` edge `0.0217` maxDD `-12.5811`
- `market_context_high->commodity_24h` score `-3.4404` n `116` status `ready` deltaP `0.1616` edge `-0.0777` maxDD `-11.1392`
- `market_context_high->equity_1h` score `-3.4432` n `145` status `ready` deltaP `-6.7871` edge `-0.0458` maxDD `-10.3376`
- `market_context_high->fx_24h` score `-4.4304` n `116` status `ready` deltaP `-6.3099` edge `-0.0253` maxDD `-5.4803`
- `market_context_high->crypto_alt_1h` score `-4.6915` n `145` status `ready` deltaP `-5.3221` edge `-0.0887` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-5.8194` n `145` status `ready` deltaP `-7.1185` edge `-0.1146` maxDD `-16.1646`
- `market_context_high->equity_24h` score `-6.4923` n `116` status `ready` deltaP `-11.2428` edge `-0.2277` maxDD `-23.0422`
- `market_context_high->crypto_major_24h` score `-35.171` n `116` status `ready` deltaP `-24.114` edge `-1.3617` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T20:37:40.084393+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10189`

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

- `market_context_high->metal_24h` score `-0.2341` n `108` status `ready` deltaP `5.7871` edge `0.0392` maxDD `-3.6233`
- `market_context_high->fx_1h` score `-0.2523` n `132` status `ready` deltaP `3.4703` edge `-0.0014` maxDD `-0.421`
- `market_context_high->metal_1h` score `-0.6457` n `132` status `ready` deltaP `0.186` edge `-0.0024` maxDD `-1.1966`
- `market_context_high->commodity_4h` score `-0.7008` n `120` status `ready` deltaP `5.6911` edge `-0.0118` maxDD `-1.6121`
- `market_context_high->fx_4h` score `-0.8247` n `120` status `ready` deltaP `3.5671` edge `0.0018` maxDD `-0.8384`
- `market_context_high->index_1h` score `-1.4208` n `132` status `ready` deltaP `-5.4527` edge `-0.0072` maxDD `-0.9877`
- `market_context_high->index_4h` score `-1.4833` n `120` status `ready` deltaP `-11.3211` edge `-0.007` maxDD `-0.9491`
- `market_context_high->commodity_1h` score `-1.9467` n `132` status `ready` deltaP `-6.0878` edge `-0.0146` maxDD `-2.2299`
- `market_context_high->metal_4h` score `-2.1929` n `120` status `ready` deltaP `-4.6341` edge `-0.0179` maxDD `-2.3824`
- `market_context_high->index_24h` score `-2.2272` n `108` status `ready` deltaP `-14.5834` edge `-0.0362` maxDD `-1.5022`
- `market_context_high->commodity_24h` score `-2.8885` n `108` status `ready` deltaP `-1.0416` edge `-0.0973` maxDD `-5.2506`
- `market_context_high->equity_4h` score `-3.6729` n `120` status `ready` deltaP `-16.3211` edge `-0.104` maxDD `-12.646`
- `market_context_high->crypto_major_4h` score `-3.8787` n `120` status `ready` deltaP `1.1077` edge `-0.1973` maxDD `-17.9215`
- `market_context_high->fx_24h` score `-4.0052` n `108` status `ready` deltaP `-3.125` edge `-0.0185` maxDD `-4.8882`
- `market_context_high->equity_1h` score `-4.1255` n `132` status `ready` deltaP `-11.1686` edge `-0.0729` maxDD `-10.3815`
- `market_context_high->crypto_alt_1h` score `-5.2254` n `132` status `ready` deltaP `-8.3061` edge `-0.1133` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-6.281` n `132` status `ready` deltaP `-9.2134` edge `-0.1391` maxDD `-16.1646`
- `market_context_high->crypto_alt_4h` score `-7.1337` n `120` status `ready` deltaP `-3.6382` edge `-0.2188` maxDD `-22.1134`
- `market_context_high->equity_24h` score `-7.9554` n `108` status `ready` deltaP `-15.3935` edge `-0.3861` maxDD `-23.1622`
- `market_context_high->crypto_major_24h` score `-37.6966` n `108` status `ready` deltaP `-26.794` edge `-1.5543` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

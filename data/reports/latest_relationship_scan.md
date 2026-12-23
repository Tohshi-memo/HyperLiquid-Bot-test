# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T04:37:43.275057+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10108`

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

- `market_context_high->metal_24h` score `-0.2808` n `109` status `ready` deltaP `7.1802` edge `0.0282` maxDD `-2.9576`
- `market_context_high->fx_1h` score `-0.4386` n `123` status `ready` deltaP `1.5396` edge `-0.0023` maxDD `-0.5612`
- `market_context_high->commodity_1h` score `-0.739` n `123` status `ready` deltaP `-4.6212` edge `-0.0084` maxDD `-1.1093`
- `market_context_high->commodity_4h` score `-1.0839` n `118` status `ready` deltaP `4.2915` edge `-0.0137` maxDD `-0.7522`
- `market_context_high->fx_4h` score `-1.1061` n `118` status `ready` deltaP `5.2371` edge `0.0014` maxDD `-0.6122`
- `market_context_high->metal_1h` score `-1.2161` n `123` status `ready` deltaP `-2.1177` edge `-0.0056` maxDD `-1.1966`
- `market_context_high->index_4h` score `-1.4215` n `118` status `ready` deltaP `-10.3349` edge `-0.0096` maxDD `-0.6326`
- `market_context_high->metal_4h` score `-1.8776` n `118` status `ready` deltaP `-2.2375` edge `-0.0133` maxDD `-1.9267`
- `market_context_high->index_1h` score `-1.8834` n `123` status `ready` deltaP `-11.275` edge `-0.0112` maxDD `-0.9799`
- `market_context_high->commodity_24h` score `-2.9769` n `109` status `ready` deltaP `-4.1571` edge `-0.1205` maxDD `-2.3222`
- `market_context_high->crypto_alt_1h` score `-3.3324` n `123` status `ready` deltaP `-8.4514` edge `-0.1233` maxDD `-13.8071`
- `market_context_high->equity_4h` score `-3.4189` n `118` status `ready` deltaP `-14.2` edge `-0.1193` maxDD `-9.9482`
- `market_context_high->index_24h` score `-3.7201` n `109` status `ready` deltaP `-15.8098` edge `-0.0525` maxDD `-1.5022`
- `market_context_high->fx_24h` score `-3.9669` n `109` status `ready` deltaP `-2.241` edge `-0.0131` maxDD `-5.5361`
- `market_context_high->crypto_major_4h` score `-4.419` n `118` status `ready` deltaP `0.6459` edge `-0.229` maxDD `-20.6814`
- `market_context_high->equity_1h` score `-5.0781` n `123` status `ready` deltaP `-17.9056` edge `-0.1084` maxDD `-10.2987`
- `market_context_high->crypto_major_1h` score `-6.479` n `123` status `ready` deltaP `-11.7241` edge `-0.1528` maxDD `-15.7166`
- `market_context_high->crypto_alt_4h` score `-6.4867` n `118` status `ready` deltaP `-2.1703` edge `-0.2121` maxDD `-19.1195`
- `market_context_high->equity_24h` score `-15.3954` n `109` status `ready` deltaP `-19.8267` edge `-0.616` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-24.4824` n `109` status `ready` deltaP `-26.072` edge `-1.5565` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

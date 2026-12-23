# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T12:52:33.114970+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10066`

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

- `market_context_high->fx_1h` score `-0.2443` n `118` status `ready` deltaP `3.3416` edge `-0.0007` maxDD `-0.3548`
- `market_context_high->metal_24h` score `-0.2894` n `104` status `ready` deltaP `6.4904` edge `0.0191` maxDD `-2.9576`
- `market_context_high->commodity_1h` score `-0.7511` n `118` status `ready` deltaP `-4.8843` edge `-0.0082` maxDD `-1.1093`
- `market_context_high->fx_4h` score `-0.7855` n `118` status `ready` deltaP `4.1701` edge `0.0018` maxDD `-0.7573`
- `market_context_high->commodity_4h` score `-0.7965` n `118` status `ready` deltaP `3.5603` edge `-0.0141` maxDD `-1.2732`
- `market_context_high->metal_1h` score `-1.4063` n `118` status `ready` deltaP `-3.9404` edge `-0.0093` maxDD `-1.1966`
- `market_context_high->index_4h` score `-1.7109` n `118` status `ready` deltaP `-14.5722` edge `-0.0145` maxDD `-0.9491`
- `market_context_high->index_1h` score `-1.9246` n `118` status `ready` deltaP `-11.7147` edge `-0.0117` maxDD `-0.9799`
- `market_context_high->commodity_24h` score `-2.597` n `104` status `ready` deltaP `-2.3638` edge `-0.1008` maxDD `-2.3222`
- `market_context_high->metal_4h` score `-2.6897` n `118` status `ready` deltaP `-7.3713` edge `-0.0333` maxDD `-3.0024`
- `market_context_high->index_24h` score `-3.8073` n `104` status `ready` deltaP `-16.7201` edge `-0.0537` maxDD `-1.5022`
- `market_context_high->fx_24h` score `-3.8473` n `104` status `ready` deltaP `-1.7361` edge `-0.0146` maxDD `-4.8882`
- `market_context_high->equity_4h` score `-4.2996` n `118` status `ready` deltaP `-18.2849` edge `-0.1677` maxDD `-12.931`
- `market_context_high->crypto_major_4h` score `-4.5987` n `118` status `ready` deltaP `-2.4029` edge `-0.2662` maxDD `-17.9215`
- `market_context_high->equity_1h` score `-5.0945` n `118` status `ready` deltaP `-17.4515` edge `-0.1128` maxDD `-10.2987`
- `market_context_high->crypto_alt_1h` score `-5.4494` n `118` status `ready` deltaP `-10.5196` edge `-0.1364` maxDD `-13.8071`
- `market_context_high->crypto_major_1h` score `-6.8987` n `118` status `ready` deltaP `-13.7598` edge `-0.1742` maxDD `-15.7166`
- `market_context_high->crypto_alt_4h` score `-7.8184` n `118` status `ready` deltaP `-6.4567` edge `-0.2571` maxDD `-22.1109`
- `market_context_high->equity_24h` score `-9.6174` n `104` status `ready` deltaP `-17.6149` edge `-0.5808` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-40.7983` n `104` status `ready` deltaP `-29.8211` edge `-1.7926` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

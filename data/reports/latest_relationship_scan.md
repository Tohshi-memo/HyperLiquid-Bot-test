# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T13:07:34.367085+00:00`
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
- `market_context_high->metal_24h` score `-0.2863` n `104` status `ready` deltaP `6.4904` edge `0.0195` maxDD `-2.9576`
- `market_context_high->commodity_1h` score `-0.7418` n `118` status `ready` deltaP `-4.7346` edge `-0.008` maxDD `-1.1093`
- `market_context_high->fx_4h` score `-0.776` n `118` status `ready` deltaP `4.3225` edge `0.002` maxDD `-0.7573`
- `market_context_high->commodity_4h` score `-0.7847` n `118` status `ready` deltaP `3.7127` edge `-0.0136` maxDD `-1.2732`
- `market_context_high->metal_1h` score `-1.4075` n `118` status `ready` deltaP `-3.9404` edge `-0.0094` maxDD `-1.1966`
- `market_context_high->index_4h` score `-1.7117` n `118` status `ready` deltaP `-14.5722` edge `-0.0146` maxDD `-0.9491`
- `market_context_high->index_1h` score `-1.9234` n `118` status `ready` deltaP `-11.7147` edge `-0.0116` maxDD `-0.9799`
- `market_context_high->commodity_24h` score `-2.5447` n `104` status `ready` deltaP `-2.1902` edge `-0.0976` maxDD `-2.3222`
- `market_context_high->metal_4h` score `-2.7067` n `118` status `ready` deltaP `-7.5237` edge `-0.0337` maxDD `-3.0024`
- `market_context_high->index_24h` score `-3.8025` n `104` status `ready` deltaP `-16.7201` edge `-0.0533` maxDD `-1.5022`
- `market_context_high->fx_24h` score `-3.8485` n `104` status `ready` deltaP `-1.7361` edge `-0.0147` maxDD `-4.8882`
- `market_context_high->equity_4h` score `-4.3177` n `118` status `ready` deltaP `-18.4373` edge `-0.169` maxDD `-12.931`
- `market_context_high->crypto_major_4h` score `-4.6267` n `118` status `ready` deltaP `-2.4029` edge `-0.2698` maxDD `-17.9215`
- `market_context_high->equity_1h` score `-5.0861` n `118` status `ready` deltaP `-17.4515` edge `-0.1121` maxDD `-10.2987`
- `market_context_high->crypto_alt_1h` score `-5.4506` n `118` status `ready` deltaP `-10.5196` edge `-0.1365` maxDD `-13.8071`
- `market_context_high->crypto_major_1h` score `-6.9154` n `118` status `ready` deltaP `-13.9095` edge `-0.1746` maxDD `-15.7166`
- `market_context_high->crypto_alt_4h` score `-7.857` n `118` status `ready` deltaP `-6.6091` edge `-0.2593` maxDD `-22.1109`
- `market_context_high->equity_24h` score `-9.5667` n `104` status `ready` deltaP `-17.6149` edge `-0.5743` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-40.7935` n `104` status `ready` deltaP `-29.8211` edge `-1.7922` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

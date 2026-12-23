# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T12:22:31.310086+00:00`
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

- `market_context_high->fx_1h` score `-0.2191` n `118` status `ready` deltaP `3.641` edge `-0.0006` maxDD `-0.3548`
- `market_context_high->metal_24h` score `-0.2964` n `104` status `ready` deltaP `6.4904` edge `0.0182` maxDD `-2.9576`
- `market_context_high->commodity_1h` score `-0.7488` n `118` status `ready` deltaP `-4.8843` edge `-0.0079` maxDD `-1.1093`
- `market_context_high->fx_4h` score `-0.7942` n `118` status `ready` deltaP `4.0176` edge `0.0017` maxDD `-0.7573`
- `market_context_high->commodity_4h` score `-0.8225` n `118` status `ready` deltaP `3.2554` edge `-0.0154` maxDD `-1.2732`
- `market_context_high->metal_1h` score `-1.4207` n `118` status `ready` deltaP `-4.0901` edge `-0.0095` maxDD `-1.1966`
- `market_context_high->index_4h` score `-1.7022` n `118` status `ready` deltaP `-14.4197` edge `-0.0144` maxDD `-0.9491`
- `market_context_high->index_1h` score `-1.9497` n `118` status `ready` deltaP `-12.0141` edge `-0.0118` maxDD `-0.9799`
- `market_context_high->metal_4h` score `-2.6533` n `118` status `ready` deltaP `-7.0664` edge `-0.0323` maxDD `-3.0024`
- `market_context_high->commodity_24h` score `-2.6836` n `104` status `ready` deltaP `-2.711` edge `-0.1057` maxDD `-2.3222`
- `market_context_high->index_24h` score `-3.8205` n `104` status `ready` deltaP `-16.7201` edge `-0.0548` maxDD `-1.5022`
- `market_context_high->fx_24h` score `-3.8473` n `104` status `ready` deltaP `-1.7361` edge `-0.0146` maxDD `-4.8882`
- `market_context_high->equity_4h` score `-4.276` n `118` status `ready` deltaP `-17.98` edge `-0.1667` maxDD `-12.931`
- `market_context_high->crypto_major_4h` score `-4.5338` n `118` status `ready` deltaP `-2.2504` edge `-0.2589` maxDD `-17.9215`
- `market_context_high->equity_1h` score `-5.1341` n `118` status `ready` deltaP `-17.7509` edge `-0.1141` maxDD `-10.2987`
- `market_context_high->crypto_alt_1h` score `-5.4458` n `118` status `ready` deltaP `-10.5196` edge `-0.1361` maxDD `-13.8071`
- `market_context_high->crypto_major_1h` score `-6.8615` n `118` status `ready` deltaP `-13.4604` edge `-0.1731` maxDD `-15.7166`
- `market_context_high->crypto_alt_4h` score `-7.7448` n `118` status `ready` deltaP `-6.1518` edge `-0.253` maxDD `-22.1109`
- `market_context_high->equity_24h` score `-9.738` n `104` status `ready` deltaP `-17.7885` edge `-0.5951` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-40.8103` n `104` status `ready` deltaP `-29.8211` edge `-1.7936` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

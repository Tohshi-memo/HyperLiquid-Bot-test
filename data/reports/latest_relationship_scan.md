# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T12:52:27.454444+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8320`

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

- `market_context_high->equity_24h` score `6.6885` n `80` status `ready` deltaP `18.6806` edge `0.4525` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `2.3117` n `80` status `ready` deltaP `27.9514` edge `0.0063` maxDD `0.0`
- `market_context_high->index_24h` score `1.3941` n `80` status `ready` deltaP `16.0764` edge `0.0617` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.2441` n `92` status `ready` deltaP `8.3181` edge `-0.0001` maxDD `-0.2578`
- `market_context_high->commodity_1h` score `-0.4252` n `92` status `ready` deltaP `-2.2455` edge `0.0067` maxDD `-0.366`
- `market_context_high->metal_1h` score `-0.5652` n `92` status `ready` deltaP `-0.9763` edge `-0.0077` maxDD `-0.6603`
- `market_context_high->fx_24h` score `-0.618` n `80` status `ready` deltaP `3.7153` edge `-0.0154` maxDD `-1.7545`
- `market_context_high->index_1h` score `-0.6519` n `92` status `ready` deltaP `-3.9703` edge `-0.0059` maxDD `-0.4295`
- `market_context_high->metal_4h` score `-0.7195` n `92` status `ready` deltaP `-2.8234` edge `0.0002` maxDD `-0.5561`
- `market_context_high->fx_4h` score `-1.017` n `92` status `ready` deltaP `-1.299` edge `-0.0093` maxDD `-1.3434`
- `market_context_high->metal_24h` score `-1.1535` n `80` status `ready` deltaP `1.4931` edge `-0.0531` maxDD `-1.3792`
- `market_context_high->equity_4h` score `-1.287` n `92` status `ready` deltaP `-3.1085` edge `0.0594` maxDD `-6.9605`
- `market_context_high->commodity_4h` score `-1.5973` n `92` status `ready` deltaP `-15.3698` edge `0.0322` maxDD `-1.0946`
- `market_context_high->index_4h` score `-1.8196` n `92` status `ready` deltaP `-9.418` edge `0.0043` maxDD `-0.984`
- `market_context_high->equity_1h` score `-2.0797` n `92` status `ready` deltaP `-4.1916` edge `-0.0523` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-2.294` n `92` status `ready` deltaP `-8.3963` edge `-0.0393` maxDD `-13.2394`
- `market_context_high->crypto_major_4h` score `-2.3655` n `92` status `ready` deltaP `3.7115` edge `0.1491` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.5891` n `92` status `ready` deltaP `-13.3494` edge `-0.1204` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-8.772` n `92` status `ready` deltaP `-12.8381` edge `-0.2397` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-9.4842` n `80` status `ready` deltaP `-19.4097` edge `-0.0692` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

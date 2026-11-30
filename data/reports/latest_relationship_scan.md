# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T10:07:31.975242+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8758`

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

- `market_context_high->equity_24h` score `6.0393` n `77` status `ready` deltaP `18.0962` edge `0.4023` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `2.5394` n `77` status `ready` deltaP `29.6875` edge `0.0137` maxDD `0.0`
- `market_context_high->index_24h` score `1.237` n `77` status `ready` deltaP `15.492` edge `0.0525` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.2683` n `92` status `ready` deltaP `8.7672` edge `0.0` maxDD `-0.2578`
- `market_context_high->fx_24h` score `-0.3497` n `77` status `ready` deltaP `5.7608` edge `-0.012` maxDD `-1.3658`
- `market_context_high->commodity_1h` score `-0.4314` n `92` status `ready` deltaP `-2.3952` edge `0.0069` maxDD `-0.366`
- `market_context_high->metal_1h` score `-0.5629` n `92` status `ready` deltaP `-0.9763` edge `-0.0074` maxDD `-0.6603`
- `market_context_high->index_1h` score `-0.6324` n `92` status `ready` deltaP `-3.6709` edge `-0.0054` maxDD `-0.4295`
- `market_context_high->metal_4h` score `-0.8901` n `92` status `ready` deltaP `-4.5002` edge `-0.0105` maxDD `-0.5561`
- `market_context_high->fx_4h` score `-0.9772` n `92` status `ready` deltaP `-1.1466` edge `-0.007` maxDD `-1.3434`
- `market_context_high->metal_24h` score `-1.1389` n `77` status `ready` deltaP `1.2198` edge `-0.0494` maxDD `-1.3792`
- `market_context_high->commodity_4h` score `-1.5419` n `92` status `ready` deltaP `-15.3698` edge `0.0393` maxDD `-1.0946`
- `market_context_high->index_4h` score `-1.9714` n `92` status `ready` deltaP `-10.9424` edge `-0.005` maxDD `-0.984`
- `market_context_high->equity_1h` score `-1.9922` n `92` status `ready` deltaP `-3.5928` edge `-0.049` maxDD `-3.7783`
- `market_context_high->equity_4h` score `-2.0278` n `92` status `ready` deltaP `-4.7853` edge `-0.0244` maxDD `-6.9605`
- `market_context_high->crypto_major_1h` score `-2.308` n `92` status `ready` deltaP `-8.546` edge `-0.0401` maxDD `-13.2394`
- `market_context_high->crypto_major_4h` score `-2.9947` n `92` status `ready` deltaP `2.1872` edge `0.0786` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.5447` n `92` status `ready` deltaP `-13.1997` edge `-0.1177` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-9.1985` n `92` status `ready` deltaP `-13.6003` edge `-0.2893` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-10.0169` n `77` status `ready` deltaP `-20.1299` edge `-0.1327` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

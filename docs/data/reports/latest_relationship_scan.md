# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-24T12:22:35.049284+00:00`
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

- `market_context_high->metal_24h` score `-0.3306` n `116` status `ready` deltaP `6.256` edge `0.0237` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.3457` n `145` status `ready` deltaP `5.0547` edge `0.0036` maxDD `-1.1966`
- `market_context_high->index_1h` score `-0.6525` n `145` status `ready` deltaP `-0.8259` edge `-0.0033` maxDD `-0.9877`
- `market_context_high->fx_1h` score `-0.7244` n `145` status `ready` deltaP `-0.8848` edge `-0.0026` maxDD `-0.4826`
- `market_context_high->metal_4h` score `-0.8939` n `145` status `ready` deltaP `1.9565` edge `0.0063` maxDD `-2.3824`
- `market_context_high->commodity_4h` score `-1.2132` n `145` status `ready` deltaP `5.4479` edge `-0.0065` maxDD `-2.8067`
- `market_context_high->index_4h` score `-1.5418` n `145` status `ready` deltaP `-4.0033` edge `0.0059` maxDD `-0.9491`
- `market_context_high->commodity_1h` score `-1.6772` n `145` status `ready` deltaP `-3.1995` edge `-0.0114` maxDD `-2.2299`
- `market_context_high->fx_4h` score `-1.8365` n `145` status `ready` deltaP `-2.4065` edge `-0.0027` maxDD `-1.0771`
- `market_context_high->index_24h` score `-1.8665` n `116` status `ready` deltaP `-10.7519` edge `-0.0155` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-2.5897` n `145` status `ready` deltaP `6.7263` edge `-0.0695` maxDD `-17.9215`
- `market_context_high->crypto_alt_4h` score `-3.012` n `145` status `ready` deltaP `5.4699` edge `-0.0712` maxDD `-22.1134`
- `market_context_high->equity_4h` score `-3.2987` n `145` status `ready` deltaP `-6.9943` edge `0.029` maxDD `-12.5811`
- `market_context_high->equity_1h` score `-3.3701` n `145` status `ready` deltaP `-6.4877` edge `-0.0417` maxDD `-10.3376`
- `market_context_high->commodity_24h` score `-3.4116` n `116` status `ready` deltaP `0.1616` edge `-0.0753` maxDD `-11.1392`
- `market_context_high->fx_24h` score `-4.3828` n `116` status `ready` deltaP `-5.789` edge `-0.0248` maxDD `-5.4803`
- `market_context_high->crypto_alt_1h` score `-4.6148` n `145` status `ready` deltaP `-4.7233` edge `-0.0863` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-5.6791` n `145` status `ready` deltaP `-6.37` edge `-0.1079` maxDD `-16.1646`
- `market_context_high->equity_24h` score `-6.6561` n `116` status `ready` deltaP `-11.2428` edge `-0.2487` maxDD `-23.0422`
- `market_context_high->crypto_major_24h` score `-36.2414` n `116` status `ready` deltaP `-26.5445` edge `-1.4347` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

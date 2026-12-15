# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-15T22:22:44.175060+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8607`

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

- `news_risk_high->unknown_4h` score `747.8717` n `39` status `ready` deltaP `2.0638` edge `62.3161` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `714.4278` n `48` status `ready` deltaP `4.6875` edge `59.5044` maxDD `0.0`
- `market_context_high->unknown_4h` score `383.3381` n `48` status `ready` deltaP `9.7561` edge `31.8798` maxDD `0.0`
- `market_context_high->unknown_1h` score `171.1979` n `48` status `ready` deltaP `3.8174` edge `14.2481` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `22.7527` n `48` status `ready` deltaP `41.3194` edge `1.6866` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `14.0132` n `48` status `ready` deltaP `34.8958` edge `1.6422` maxDD `-4.5951`
- `market_context_high->equity_24h` score `13.0922` n `48` status `ready` deltaP `39.5833` edge `1.5004` maxDD `-5.197`
- `news_risk_high->commodity_24h` score `5.1187` n `39` status `ready` deltaP `45.3259` edge `0.3803` maxDD `-0.4321`
- `market_context_high->index_24h` score `3.1376` n `48` status `ready` deltaP `42.0139` edge `0.1467` maxDD `-0.2963`
- `market_context_high->metal_24h` score `2.4223` n `48` status `ready` deltaP `22.743` edge `0.2132` maxDD `-1.6753`
- `market_context_high->fx_4h` score `2.3928` n `48` status `ready` deltaP `29.3699` edge `0.0249` maxDD `-0.0372`
- `market_context_high->crypto_alt_4h` score `2.1359` n `48` status `ready` deltaP `10.0101` edge `0.1977` maxDD `-3.5821`
- `market_context_high->fx_24h` score `1.9592` n `48` status `ready` deltaP `24.6528` edge `0.0361` maxDD `-0.3081`
- `market_context_high->metal_4h` score `1.7124` n `48` status `ready` deltaP `15.5488` edge `0.0613` maxDD `-0.1143`
- `market_context_high->crypto_alt_1h` score `1.7086` n `48` status `ready` deltaP `15.6562` edge `0.0806` maxDD `-2.0741`
- `news_risk_high->metal_4h` score `1.3538` n `39` status `ready` deltaP `18.5937` edge `0.023` maxDD `-0.0649`
- `news_risk_high->commodity_4h` score `1.0917` n `39` status `ready` deltaP `18.3005` edge `0.0511` maxDD `-0.3182`
- `news_risk_high->fx_4h` score `0.8492` n `39` status `ready` deltaP `15.2674` edge `0.0036` maxDD `-0.1029`
- `market_context_high->crypto_major_4h` score `0.7619` n `48` status `ready` deltaP `1.4228` edge `0.3537` maxDD `-13.5743`
- `market_context_high->fx_1h` score `0.6205` n `48` status `ready` deltaP `14.5833` edge `0.0041` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

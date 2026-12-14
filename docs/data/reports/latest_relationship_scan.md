# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T19:07:31.329345+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9248`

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

- `market_context_high->unknown_24h` score `904.6016` n `48` status `ready` deltaP `3.8194` edge `75.358` maxDD `0.0`
- `news_risk_high->unknown_4h` score `756.1051` n `39` status `ready` deltaP `2.2162` edge `63.0012` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `391.5715` n `48` status `ready` deltaP `9.9085` edge `32.5649` maxDD `0.0`
- `market_context_high->unknown_1h` score `158.7589` n `48` status `ready` deltaP `3.0689` edge `13.2165` maxDD `-0.231`
- `news_risk_high->unknown_24h` score `146.1213` n `39` status `ready` deltaP `-3.8729` edge `12.2123` maxDD `-0.1095`
- `market_context_high->crypto_alt_24h` score `15.6789` n `48` status `ready` deltaP `33.5069` edge `1.1492` maxDD `-2.2802`
- `market_context_high->equity_24h` score `10.0168` n `48` status `ready` deltaP `29.3402` edge `1.1744` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `6.7839` n `48` status `ready` deltaP `19.9652` edge `0.8149` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `4.132` n `39` status `ready` deltaP `35.9509` edge `0.3163` maxDD `-0.4321`
- `market_context_high->fx_4h` score `2.6045` n `48` status `ready` deltaP `31.6565` edge `0.0273` maxDD `-0.0372`
- `market_context_high->index_24h` score `2.2484` n `48` status `ready` deltaP `31.4236` edge `0.1033` maxDD `-0.2963`
- `market_context_high->metal_24h` score `2.2435` n `48` status `ready` deltaP `23.6111` edge `0.1845` maxDD `-1.6753`
- `market_context_high->metal_4h` score `2.2034` n `48` status `ready` deltaP `19.5122` edge `0.0758` maxDD `-0.1143`
- `news_risk_high->metal_4h` score `1.8448` n `39` status `ready` deltaP `22.5571` edge `0.0375` maxDD `-0.0649`
- `market_context_high->fx_24h` score `1.5299` n `48` status `ready` deltaP `20.4861` edge `0.0281` maxDD `-0.3081`
- `market_context_high->crypto_alt_1h` score `1.4016` n `48` status `ready` deltaP `14.1592` edge `0.065` maxDD `-2.0741`
- `market_context_high->crypto_alt_4h` score `1.1256` n `48` status `ready` deltaP `7.2662` edge `0.1318` maxDD `-3.5821`
- `news_risk_high->fx_4h` score `1.0609` n `39` status `ready` deltaP `17.554` edge `0.006` maxDD `-0.1029`
- `news_risk_high->commodity_4h` score `0.821` n `39` status `ready` deltaP `15.4042` edge `0.0357` maxDD `-0.3182`
- `market_context_high->fx_1h` score `0.7038` n `48` status `ready` deltaP `16.0803` edge `0.0048` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

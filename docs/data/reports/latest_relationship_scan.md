# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T18:22:42.684320+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8408`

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

- `market_context_high->equity_24h` score `4.3044` n `80` status `ready` deltaP `15.7292` edge `0.2735` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `2.4144` n `80` status `ready` deltaP `28.125` edge `0.0137` maxDD `0.0`
- `market_context_high->index_24h` score `0.9768` n `80` status `ready` deltaP `13.125` edge `0.0466` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.2402` n `92` status `ready` deltaP `8.3181` edge `-0.0006` maxDD `-0.2578`
- `market_context_high->fx_24h` score `-0.2969` n `80` status `ready` deltaP `7.5347` edge `0.0003` maxDD `-1.7545`
- `market_context_high->commodity_1h` score `-0.4275` n `92` status `ready` deltaP `-2.0958` edge `0.0054` maxDD `-0.366`
- `market_context_high->metal_1h` score `-0.5768` n `92` status `ready` deltaP `-1.7248` edge `-0.0042` maxDD `-0.6603`
- `market_context_high->index_1h` score `-0.6541` n `92` status `ready` deltaP `-4.4194` edge `-0.0032` maxDD `-0.4295`
- `market_context_high->metal_4h` score `-0.6637` n `92` status `ready` deltaP `-2.3661` edge `0.0043` maxDD `-0.5561`
- `market_context_high->fx_4h` score `-1.0146` n `92` status `ready` deltaP `-1.299` edge `-0.0091` maxDD `-1.3434`
- `market_context_high->metal_24h` score `-1.3075` n `80` status `ready` deltaP `1.6667` edge `-0.074` maxDD `-1.3792`
- `market_context_high->equity_4h` score `-1.3638` n `92` status `ready` deltaP `-4.4804` edge `0.0587` maxDD `-6.9605`
- `market_context_high->commodity_4h` score `-1.6216` n `92` status `ready` deltaP `-15.5223` edge `0.0301` maxDD `-1.0946`
- `market_context_high->index_4h` score `-1.8413` n `92` status `ready` deltaP `-10.1802` edge `0.0066` maxDD `-0.984`
- `market_context_high->equity_1h` score `-1.8948` n `92` status `ready` deltaP `-4.6407` edge `-0.0339` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-2.2564` n `92` status `ready` deltaP `-9.4442` edge `-0.0275` maxDD `-13.2394`
- `market_context_high->crypto_major_4h` score `-2.5399` n `92` status `ready` deltaP `4.1689` edge `0.1237` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.505` n `92` status `ready` deltaP `-14.0979` edge `-0.1084` maxDD `-16.8423`
- `market_context_high->unknown_4h` score `-6.2597` n `92` status `ready` deltaP `1.7895` edge `-0.5269` maxDD `-0.2001`
- `market_context_high->crypto_alt_4h` score `-8.9389` n `92` status `ready` deltaP `-12.8381` edge `-0.2611` maxDD `-52.6129`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T18:07:46.903125+00:00`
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

- `market_context_high->equity_24h` score `4.4479` n `80` status `ready` deltaP `15.9028` edge `0.2843` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `2.3873` n `80` status `ready` deltaP `27.9514` edge `0.0126` maxDD `0.0`
- `market_context_high->index_24h` score `1.0015` n `80` status `ready` deltaP `13.2986` edge `0.0475` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.2402` n `92` status `ready` deltaP `8.3181` edge `-0.0006` maxDD `-0.2578`
- `market_context_high->fx_24h` score `-0.313` n `80` status `ready` deltaP `7.3611` edge `-0.0006` maxDD `-1.7545`
- `market_context_high->commodity_1h` score `-0.4275` n `92` status `ready` deltaP `-2.0958` edge `0.0054` maxDD `-0.366`
- `market_context_high->metal_1h` score `-0.5683` n `92` status `ready` deltaP `-1.5751` edge `-0.0041` maxDD `-0.6603`
- `market_context_high->metal_4h` score `-0.6527` n `92` status `ready` deltaP `-2.2137` edge `0.0047` maxDD `-0.5561`
- `market_context_high->index_1h` score `-0.6534` n `92` status `ready` deltaP `-4.4194` edge `-0.0031` maxDD `-0.4295`
- `market_context_high->fx_4h` score `-1.0146` n `92` status `ready` deltaP `-1.299` edge `-0.0091` maxDD `-1.3434`
- `market_context_high->metal_24h` score `-1.2966` n `80` status `ready` deltaP `1.6667` edge `-0.0726` maxDD `-1.3792`
- `market_context_high->equity_4h` score `-1.3309` n `92` status `ready` deltaP `-4.328` edge `0.0619` maxDD `-6.9605`
- `market_context_high->commodity_4h` score `-1.6224` n `92` status `ready` deltaP `-15.5223` edge `0.03` maxDD `-1.0946`
- `market_context_high->index_4h` score `-1.8398` n `92` status `ready` deltaP `-10.1802` edge `0.0068` maxDD `-0.984`
- `market_context_high->equity_1h` score `-1.8924` n `92` status `ready` deltaP `-4.6407` edge `-0.0337` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-2.2611` n `92` status `ready` deltaP `-9.4442` edge `-0.0281` maxDD `-13.2394`
- `market_context_high->crypto_major_4h` score `-2.5266` n `92` status `ready` deltaP `4.1689` edge `0.1254` maxDD `-24.836`
- `market_context_high->unknown_4h` score `-2.5877` n `92` status `ready` deltaP `1.7895` edge `-0.2209` maxDD `-0.2001`
- `market_context_high->crypto_alt_1h` score `-5.5074` n `92` status `ready` deltaP `-14.0979` edge `-0.1086` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-8.906` n `92` status `ready` deltaP `-12.6856` edge `-0.2579` maxDD `-52.6129`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

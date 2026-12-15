# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-15T08:07:26.209665+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8868`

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

- `news_risk_high->unknown_4h` score `755.3977` n `39` status `ready` deltaP `2.6736` edge `62.9392` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `734.5552` n `48` status `ready` deltaP `4.3403` edge `61.184` maxDD `0.0`
- `market_context_high->unknown_4h` score `390.8641` n `48` status `ready` deltaP `10.3659` edge `32.5029` maxDD `0.0`
- `market_context_high->unknown_1h` score `164.8873` n `48` status `ready` deltaP `2.9192` edge `13.7282` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `19.9325` n `48` status `ready` deltaP `38.5417` edge `1.4701` maxDD `-2.2802`
- `market_context_high->equity_24h` score `11.5847` n `48` status `ready` deltaP `34.2014` edge `1.343` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `9.5975` n `48` status `ready` deltaP `25.1736` edge `1.1409` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `4.9273` n `39` status `ready` deltaP `44.6314` edge `0.3604` maxDD `-0.4321`
- `market_context_high->crypto_alt_4h` score `3.0772` n `48` status `ready` deltaP `13.2113` edge `0.2548` maxDD `-3.5821`
- `market_context_high->index_24h` score `2.692` n `48` status `ready` deltaP `36.8056` edge `0.1243` maxDD `-0.2963`
- `market_context_high->fx_4h` score `2.5196` n `48` status `ready` deltaP `30.8943` edge `0.0253` maxDD `-0.0372`
- `market_context_high->metal_24h` score `2.4885` n `48` status `ready` deltaP `23.6111` edge `0.2159` maxDD `-1.6753`
- `market_context_high->metal_4h` score `2.1226` n `48` status `ready` deltaP `19.2073` edge `0.0711` maxDD `-0.1143`
- `market_context_high->fx_24h` score `2.006` n `48` status `ready` deltaP `24.6528` edge `0.04` maxDD `-0.3081`
- `market_context_high->crypto_alt_1h` score `1.9556` n `48` status `ready` deltaP `16.8538` edge `0.0932` maxDD `-2.0741`
- `news_risk_high->metal_4h` score `1.764` n `39` status `ready` deltaP `22.2522` edge `0.0328` maxDD `-0.0649`
- `market_context_high->crypto_major_4h` score `1.4193` n `48` status `ready` deltaP `4.1667` edge `0.4197` maxDD `-13.5743`
- `news_risk_high->commodity_4h` score `1.0197` n `39` status `ready` deltaP `17.9957` edge `0.0439` maxDD `-0.3182`
- `news_risk_high->fx_4h` score `0.9759` n `39` status `ready` deltaP `16.7918` edge `0.004` maxDD `-0.1029`
- `market_context_high->equity_4h` score `0.8409` n `48` status `ready` deltaP `5.0305` edge `0.1513` maxDD `-1.4961`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

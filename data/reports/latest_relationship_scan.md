# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-15T15:37:37.352393+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8637`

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

- `news_risk_high->unknown_4h` score `747.3743` n `39` status `ready` deltaP `2.5211` edge `62.2716` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `725.9975` n `48` status `ready` deltaP `4.5139` edge `60.4697` maxDD `0.0`
- `market_context_high->unknown_4h` score `382.8407` n `48` status `ready` deltaP `10.2134` edge `31.8353` maxDD `0.0`
- `market_context_high->unknown_1h` score `167.8104` n `48` status `ready` deltaP `3.2186` edge `13.9698` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `21.4274` n `48` status `ready` deltaP `39.0625` edge `1.5912` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `11.8491` n `48` status `ready` deltaP `30.2083` edge `1.396` maxDD `-4.5951`
- `market_context_high->equity_24h` score `11.8201` n `48` status `ready` deltaP `35.0694` edge `1.3674` maxDD `-5.197`
- `news_risk_high->commodity_24h` score `5.0414` n `39` status `ready` deltaP `45.3259` edge `0.3704` maxDD `-0.4321`
- `market_context_high->index_24h` score `2.8098` n `48` status `ready` deltaP `38.0208` edge `0.1313` maxDD `-0.2963`
- `market_context_high->metal_24h` score `2.4974` n `48` status `ready` deltaP `23.4375` edge `0.2182` maxDD `-1.6753`
- `market_context_high->fx_4h` score `2.411` n `48` status `ready` deltaP `29.5223` edge `0.0254` maxDD `-0.0372`
- `market_context_high->crypto_alt_4h` score `2.2773` n `48` status `ready` deltaP `10.7723` edge `0.2044` maxDD `-3.5821`
- `market_context_high->fx_24h` score `2.0372` n `48` status `ready` deltaP `24.6528` edge `0.0426` maxDD `-0.3081`
- `market_context_high->metal_4h` score `1.8895` n `48` status `ready` deltaP `17.0732` edge `0.0659` maxDD `-0.1143`
- `market_context_high->crypto_alt_1h` score `1.7649` n `48` status `ready` deltaP `16.1053` edge `0.0823` maxDD `-2.0741`
- `news_risk_high->metal_4h` score `1.5309` n `39` status `ready` deltaP `20.1181` edge `0.0276` maxDD `-0.0649`
- `news_risk_high->commodity_4h` score `1.0272` n `39` status `ready` deltaP `17.6908` edge `0.0469` maxDD `-0.3182`
- `news_risk_high->fx_4h` score `0.8673` n `39` status `ready` deltaP `15.4198` edge `0.0041` maxDD `-0.1029`
- `market_context_high->crypto_major_4h` score `0.8101` n `48` status `ready` deltaP `2.185` edge `0.3548` maxDD `-13.5743`
- `market_context_high->fx_1h` score `0.6602` n `48` status `ready` deltaP `15.3318` edge `0.0042` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

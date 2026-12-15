# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-15T18:52:30.216725+00:00`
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

- `news_risk_high->unknown_4h` score `743.1503` n `39` status `ready` deltaP `2.5211` edge `61.9196` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `719.7779` n `48` status `ready` deltaP `4.5139` edge `59.9514` maxDD `0.0`
- `market_context_high->unknown_4h` score `378.6167` n `48` status `ready` deltaP `10.2134` edge `31.4833` maxDD `0.0`
- `market_context_high->unknown_1h` score `166.482` n `48` status `ready` deltaP `3.6677` edge `13.8561` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `22.5131` n `48` status `ready` deltaP `40.7986` edge `1.6701` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `13.248` n `48` status `ready` deltaP `32.4652` edge `1.5603` maxDD `-4.5951`
- `market_context_high->equity_24h` score `12.501` n `48` status `ready` deltaP `37.1527` edge `1.4408` maxDD `-5.197`
- `news_risk_high->commodity_24h` score `5.0937` n `39` status `ready` deltaP `45.3259` edge `0.3771` maxDD `-0.4321`
- `market_context_high->index_24h` score `2.9935` n `48` status `ready` deltaP `40.2778` edge `0.1398` maxDD `-0.2963`
- `market_context_high->crypto_alt_4h` score `2.5606` n `48` status `ready` deltaP `11.8394` edge `0.2209` maxDD `-3.5821`
- `market_context_high->metal_24h` score `2.4841` n `48` status `ready` deltaP `23.4375` edge `0.2165` maxDD `-1.6753`
- `market_context_high->fx_4h` score `2.3672` n `48` status `ready` deltaP `29.065` edge `0.0248` maxDD `-0.0372`
- `market_context_high->fx_24h` score `2.0024` n `48` status `ready` deltaP `24.6528` edge `0.0397` maxDD `-0.3081`
- `market_context_high->metal_4h` score `1.8265` n `48` status `ready` deltaP `16.6159` edge `0.0637` maxDD `-0.1143`
- `market_context_high->crypto_alt_1h` score `1.7757` n `48` status `ready` deltaP `16.1053` edge `0.0832` maxDD `-2.0741`
- `news_risk_high->metal_4h` score `1.4679` n `39` status `ready` deltaP `19.6608` edge `0.0254` maxDD `-0.0649`
- `news_risk_high->commodity_4h` score `1.1676` n `39` status `ready` deltaP `19.5201` edge `0.0527` maxDD `-0.3182`
- `market_context_high->crypto_major_4h` score `1.0743` n `48` status `ready` deltaP `2.9472` edge `0.3836` maxDD `-13.5743`
- `news_risk_high->fx_4h` score `0.8236` n `39` status `ready` deltaP `14.9625` edge `0.0035` maxDD `-0.1029`
- `market_context_high->fx_1h` score `0.6034` n `48` status `ready` deltaP `14.2839` edge `0.0039` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

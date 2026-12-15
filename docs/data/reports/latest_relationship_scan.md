# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-15T19:07:24.297511+00:00`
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

- `news_risk_high->unknown_4h` score `742.6607` n `39` status `ready` deltaP `2.5211` edge `61.8788` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `719.1263` n `48` status `ready` deltaP `4.5139` edge `59.8971` maxDD `0.0`
- `market_context_high->unknown_4h` score `378.1271` n `48` status `ready` deltaP `10.2134` edge `31.4425` maxDD `0.0`
- `market_context_high->unknown_1h` score `166.5624` n `48` status `ready` deltaP `3.6677` edge `13.8628` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `22.5527` n `48` status `ready` deltaP `40.7986` edge `1.6734` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `13.3202` n `48` status `ready` deltaP `32.6389` edge `1.5684` maxDD `-4.5951`
- `market_context_high->equity_24h` score `12.5482` n `48` status `ready` deltaP `37.3264` edge `1.4457` maxDD `-5.197`
- `news_risk_high->commodity_24h` score `5.0992` n `39` status `ready` deltaP `45.3259` edge `0.3778` maxDD `-0.4321`
- `market_context_high->index_24h` score `3.0072` n `48` status `ready` deltaP `40.4514` edge `0.1404` maxDD `-0.2963`
- `market_context_high->crypto_alt_4h` score `2.5304` n `48` status `ready` deltaP `11.687` edge `0.2194` maxDD `-3.5821`
- `market_context_high->metal_24h` score `2.4802` n `48` status `ready` deltaP `23.4375` edge `0.216` maxDD `-1.6753`
- `market_context_high->fx_4h` score `2.3538` n `48` status `ready` deltaP `28.9126` edge `0.0247` maxDD `-0.0372`
- `market_context_high->fx_24h` score `1.9988` n `48` status `ready` deltaP `24.6528` edge `0.0394` maxDD `-0.3081`
- `market_context_high->metal_4h` score `1.8131` n `48` status `ready` deltaP `16.4634` edge `0.0636` maxDD `-0.1143`
- `market_context_high->crypto_alt_1h` score `1.7757` n `48` status `ready` deltaP `16.1053` edge `0.0832` maxDD `-2.0741`
- `news_risk_high->metal_4h` score `1.4545` n `39` status `ready` deltaP `19.5083` edge `0.0253` maxDD `-0.0649`
- `news_risk_high->commodity_4h` score `1.1786` n `39` status `ready` deltaP `19.6725` edge `0.0531` maxDD `-0.3182`
- `market_context_high->crypto_major_4h` score `1.0446` n `48` status `ready` deltaP `2.7947` edge `0.3808` maxDD `-13.5743`
- `news_risk_high->fx_4h` score `0.8102` n `39` status `ready` deltaP `14.8101` edge `0.0034` maxDD `-0.1029`
- `market_context_high->fx_1h` score `0.6112` n `48` status `ready` deltaP `14.4336` edge `0.0039` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

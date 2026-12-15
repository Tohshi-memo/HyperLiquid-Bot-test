# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-15T04:22:34.005909+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8751`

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

- `market_context_high->unknown_24h` score `811.234` n `48` status `ready` deltaP `4.3403` edge `67.5739` maxDD `0.0`
- `news_risk_high->unknown_4h` score `750.6469` n `39` status `ready` deltaP `2.6736` edge `62.5433` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `386.1133` n `48` status `ready` deltaP `10.3659` edge `32.107` maxDD `0.0`
- `market_context_high->unknown_1h` score `161.1949` n `48` status `ready` deltaP `2.9192` edge `13.4205` maxDD `-0.231`
- `news_risk_high->unknown_24h` score `52.7538` n `39` status `ready` deltaP `-3.352` edge `4.4282` maxDD `-0.1095`
- `market_context_high->crypto_alt_24h` score `18.8345` n `48` status `ready` deltaP `38.5417` edge `1.3786` maxDD `-2.2802`
- `market_context_high->equity_24h` score `11.7235` n `48` status `ready` deltaP `34.2014` edge `1.3608` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `8.6461` n `48` status `ready` deltaP `24.6527` edge `1.0224` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `4.705` n `39` status `ready` deltaP `42.2009` edge `0.3481` maxDD `-0.4321`
- `market_context_high->index_24h` score `2.6788` n `48` status `ready` deltaP `36.8056` edge `0.1226` maxDD `-0.2963`
- `market_context_high->fx_4h` score `2.6277` n `48` status `ready` deltaP `31.9613` edge `0.0272` maxDD `-0.0372`
- `market_context_high->crypto_alt_4h` score `2.5935` n `48` status `ready` deltaP `11.2296` edge `0.2277` maxDD `-3.5821`
- `market_context_high->metal_24h` score `2.497` n `48` status `ready` deltaP `23.6111` edge `0.217` maxDD `-1.6753`
- `market_context_high->metal_4h` score `2.3712` n `48` status `ready` deltaP `21.189` edge `0.0786` maxDD `-0.1143`
- `news_risk_high->metal_4h` score `2.0126` n `39` status `ready` deltaP `24.2339` edge `0.0403` maxDD `-0.0649`
- `market_context_high->fx_24h` score `2.0096` n `48` status `ready` deltaP `24.6528` edge `0.0403` maxDD `-0.3081`
- `market_context_high->crypto_alt_1h` score `1.7578` n `48` status `ready` deltaP `15.8059` edge `0.0837` maxDD `-2.0741`
- `news_risk_high->fx_4h` score `1.0841` n `39` status `ready` deltaP `17.8588` edge `0.0059` maxDD `-0.1029`
- `market_context_high->crypto_major_4h` score `1.0538` n `48` status `ready` deltaP `2.6423` edge `0.383` maxDD `-13.5743`
- `news_risk_high->commodity_4h` score `0.9986` n `39` status `ready` deltaP `17.9957` edge `0.0412` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

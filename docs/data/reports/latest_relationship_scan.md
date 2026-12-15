# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-15T07:37:40.587091+00:00`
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

- `news_risk_high->unknown_4h` score `755.3569` n `39` status `ready` deltaP `2.6736` edge `62.9358` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `743.4016` n `48` status `ready` deltaP `4.3403` edge `61.9212` maxDD `0.0`
- `market_context_high->unknown_4h` score `390.8233` n `48` status `ready` deltaP `10.3659` edge `32.4995` maxDD `0.0`
- `market_context_high->unknown_1h` score `164.9317` n `48` status `ready` deltaP `2.9192` edge `13.7319` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `19.7621` n `48` status `ready` deltaP `38.5417` edge `1.4559` maxDD `-2.2802`
- `market_context_high->equity_24h` score `11.5987` n `48` status `ready` deltaP `34.2014` edge `1.3448` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `9.4157` n `48` status `ready` deltaP `24.8264` edge `1.1199` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `4.9105` n `39` status `ready` deltaP `44.4578` edge `0.3594` maxDD `-0.4321`
- `market_context_high->crypto_alt_4h` score `3.0` n `48` status `ready` deltaP `12.9065` edge `0.2504` maxDD `-3.5821`
- `market_context_high->index_24h` score `2.6905` n `48` status `ready` deltaP `36.8056` edge `0.1241` maxDD `-0.2963`
- `market_context_high->fx_4h` score `2.5464` n `48` status `ready` deltaP `31.1992` edge `0.0255` maxDD `-0.0372`
- `market_context_high->metal_24h` score `2.4892` n `48` status `ready` deltaP `23.6111` edge `0.216` maxDD `-1.6753`
- `market_context_high->metal_4h` score `2.159` n `48` status `ready` deltaP `19.5122` edge `0.0721` maxDD `-0.1143`
- `market_context_high->fx_24h` score `2.0072` n `48` status `ready` deltaP `24.6528` edge `0.0401` maxDD `-0.3081`
- `market_context_high->crypto_alt_1h` score `1.9292` n `48` status `ready` deltaP `16.7041` edge `0.092` maxDD `-2.0741`
- `news_risk_high->metal_4h` score `1.8004` n `39` status `ready` deltaP `22.5571` edge `0.0338` maxDD `-0.0649`
- `market_context_high->crypto_major_4h` score `1.3575` n `48` status `ready` deltaP `3.8618` edge `0.4138` maxDD `-13.5743`
- `news_risk_high->commodity_4h` score `1.0197` n `39` status `ready` deltaP `17.9957` edge `0.0439` maxDD `-0.3182`
- `news_risk_high->fx_4h` score `1.0027` n `39` status `ready` deltaP `17.0967` edge `0.0042` maxDD `-0.1029`
- `market_context_high->equity_4h` score `0.8762` n `48` status `ready` deltaP `5.3354` edge `0.1538` maxDD `-1.4961`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

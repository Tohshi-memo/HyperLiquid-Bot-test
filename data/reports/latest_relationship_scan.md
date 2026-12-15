# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-15T07:07:38.903323+00:00`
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

- `news_risk_high->unknown_4h` score `754.5769` n `39` status `ready` deltaP `2.6736` edge `62.8708` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `753.1456` n `48` status `ready` deltaP `4.3403` edge `62.7332` maxDD `0.0`
- `market_context_high->unknown_4h` score `390.0433` n `48` status `ready` deltaP `10.3659` edge `32.4345` maxDD `0.0`
- `market_context_high->unknown_1h` score `164.9533` n `48` status `ready` deltaP `2.9192` edge `13.7337` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `19.6037` n `48` status `ready` deltaP `38.5417` edge `1.4427` maxDD `-2.2802`
- `market_context_high->equity_24h` score `11.6182` n `48` status `ready` deltaP `34.2014` edge `1.3473` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `9.2538` n `48` status `ready` deltaP `24.6527` edge `1.1003` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `4.88` n `39` status `ready` deltaP `44.1106` edge `0.3578` maxDD `-0.4321`
- `market_context_high->crypto_alt_4h` score `2.9168` n `48` status `ready` deltaP `12.6016` edge `0.2455` maxDD `-3.5821`
- `market_context_high->index_24h` score `2.6897` n `48` status `ready` deltaP `36.8056` edge `0.124` maxDD `-0.2963`
- `market_context_high->fx_4h` score `2.5476` n `48` status `ready` deltaP `31.1992` edge `0.0256` maxDD `-0.0372`
- `market_context_high->metal_24h` score `2.4947` n `48` status `ready` deltaP `23.6111` edge `0.2167` maxDD `-1.6753`
- `market_context_high->metal_4h` score `2.1966` n `48` status `ready` deltaP `19.8171` edge `0.0732` maxDD `-0.1143`
- `market_context_high->fx_24h` score `2.0072` n `48` status `ready` deltaP `24.6528` edge `0.0401` maxDD `-0.3081`
- `market_context_high->crypto_alt_1h` score `1.9244` n `48` status `ready` deltaP `16.7041` edge `0.0916` maxDD `-2.0741`
- `news_risk_high->metal_4h` score `1.838` n `39` status `ready` deltaP `22.862` edge `0.0349` maxDD `-0.0649`
- `market_context_high->crypto_major_4h` score `1.287` n `48` status `ready` deltaP `3.5569` edge `0.4068` maxDD `-13.5743`
- `news_risk_high->commodity_4h` score `1.0134` n `39` status `ready` deltaP `17.9957` edge `0.0431` maxDD `-0.3182`
- `news_risk_high->fx_4h` score `1.0039` n `39` status `ready` deltaP `17.0967` edge `0.0043` maxDD `-0.1029`
- `market_context_high->equity_4h` score `0.9108` n `48` status `ready` deltaP `5.6402` edge `0.1562` maxDD `-1.4961`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

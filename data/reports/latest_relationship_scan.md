# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-15T06:22:27.182382+00:00`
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

- `market_context_high->unknown_24h` score `769.3876` n `48` status `ready` deltaP `4.3403` edge `64.0867` maxDD `0.0`
- `news_risk_high->unknown_4h` score `752.2345` n `39` status `ready` deltaP `2.6736` edge `62.6756` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `387.7009` n `48` status `ready` deltaP `10.3659` edge `32.2393` maxDD `0.0`
- `market_context_high->unknown_1h` score `164.9485` n `48` status `ready` deltaP `3.0689` edge `13.7323` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `19.4021` n `48` status `ready` deltaP `38.5417` edge `1.4259` maxDD `-2.2802`
- `market_context_high->equity_24h` score `11.6564` n `48` status `ready` deltaP `34.2014` edge `1.3522` maxDD `-5.197`
- `news_risk_high->unknown_24h` score `10.9074` n `39` status `ready` deltaP `-3.352` edge `0.941` maxDD `-0.1095`
- `market_context_high->crypto_major_24h` score `9.0736` n `48` status `ready` deltaP `24.6527` edge `1.0772` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `4.8349` n `39` status `ready` deltaP `43.5898` edge `0.3555` maxDD `-0.4321`
- `market_context_high->crypto_alt_4h` score `2.8238` n `48` status `ready` deltaP `12.1443` edge `0.2408` maxDD `-3.5821`
- `market_context_high->index_24h` score `2.6889` n `48` status `ready` deltaP `36.8056` edge `0.1239` maxDD `-0.2963`
- `market_context_high->fx_4h` score `2.5767` n `48` status `ready` deltaP `31.504` edge `0.026` maxDD `-0.0372`
- `market_context_high->metal_24h` score `2.5002` n `48` status `ready` deltaP `23.6111` edge `0.2174` maxDD `-1.6753`
- `market_context_high->metal_4h` score `2.25` n `48` status `ready` deltaP `20.2744` edge `0.0746` maxDD `-0.1143`
- `market_context_high->fx_24h` score `2.0096` n `48` status `ready` deltaP `24.6528` edge `0.0403` maxDD `-0.3081`
- `market_context_high->crypto_alt_1h` score `1.922` n `48` status `ready` deltaP `16.7041` edge `0.0914` maxDD `-2.0741`
- `news_risk_high->metal_4h` score `1.8914` n `39` status `ready` deltaP `23.3193` edge `0.0363` maxDD `-0.0649`
- `market_context_high->crypto_major_4h` score `1.2324` n `48` status `ready` deltaP `3.5569` edge `0.3998` maxDD `-13.5743`
- `news_risk_high->fx_4h` score `1.0331` n `39` status `ready` deltaP `17.4015` edge `0.0047` maxDD `-0.1029`
- `news_risk_high->commodity_4h` score `1.0095` n `39` status `ready` deltaP `17.9957` edge `0.0426` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

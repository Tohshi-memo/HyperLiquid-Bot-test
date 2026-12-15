# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-15T08:37:28.050650+00:00`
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

- `news_risk_high->unknown_4h` score `755.4565` n `39` status `ready` deltaP `2.6736` edge `62.9441` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `724.3024` n `48` status `ready` deltaP `4.3403` edge `60.3296` maxDD `0.0`
- `market_context_high->unknown_4h` score `390.9229` n `48` status `ready` deltaP `10.3659` edge `32.5078` maxDD `0.0`
- `market_context_high->unknown_1h` score `164.8957` n `48` status `ready` deltaP `2.9192` edge `13.7289` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `20.0885` n `48` status `ready` deltaP `38.5417` edge `1.4831` maxDD `-2.2802`
- `market_context_high->equity_24h` score `11.5714` n `48` status `ready` deltaP `34.2014` edge `1.3413` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `9.77` n `48` status `ready` deltaP `25.5208` edge `1.1607` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `4.9359` n `39` status `ready` deltaP `44.6314` edge `0.3615` maxDD `-0.4321`
- `market_context_high->crypto_alt_4h` score `3.1616` n `48` status `ready` deltaP `13.5162` edge `0.2598` maxDD `-3.5821`
- `market_context_high->index_24h` score `2.6936` n `48` status `ready` deltaP `36.8056` edge `0.1245` maxDD `-0.2963`
- `market_context_high->fx_4h` score `2.4928` n `48` status `ready` deltaP `30.5894` edge `0.0251` maxDD `-0.0372`
- `market_context_high->metal_24h` score `2.4642` n `48` status `ready` deltaP `23.2639` edge `0.2151` maxDD `-1.6753`
- `market_context_high->metal_4h` score `2.0874` n `48` status `ready` deltaP `18.9024` edge `0.0702` maxDD `-0.1143`
- `market_context_high->fx_24h` score `2.006` n `48` status `ready` deltaP `24.6528` edge `0.04` maxDD `-0.3081`
- `market_context_high->crypto_alt_1h` score `1.9988` n `48` status `ready` deltaP `17.0035` edge `0.0958` maxDD `-2.0741`
- `news_risk_high->metal_4h` score `1.7288` n `39` status `ready` deltaP `21.9473` edge `0.0319` maxDD `-0.0649`
- `market_context_high->crypto_major_4h` score `1.4874` n `48` status `ready` deltaP `4.4716` edge `0.4264` maxDD `-13.5743`
- `news_risk_high->commodity_4h` score `1.0102` n `39` status `ready` deltaP `17.8432` edge `0.0437` maxDD `-0.3182`
- `news_risk_high->fx_4h` score `0.9491` n `39` status `ready` deltaP `16.4869` edge `0.0038` maxDD `-0.1029`
- `market_context_high->equity_4h` score `0.8094` n `48` status `ready` deltaP `4.7256` edge `0.1493` maxDD `-1.4961`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

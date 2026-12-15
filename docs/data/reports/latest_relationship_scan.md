# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-15T15:07:36.745157+00:00`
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

- `news_risk_high->unknown_4h` score `746.8919` n `39` status `ready` deltaP `2.5211` edge `62.2314` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `725.0963` n `48` status `ready` deltaP `4.5139` edge `60.3946` maxDD `0.0`
- `market_context_high->unknown_4h` score `382.3583` n `48` status `ready` deltaP `10.2134` edge `31.7951` maxDD `0.0`
- `market_context_high->unknown_1h` score `167.7757` n `48` status `ready` deltaP `2.9192` edge `13.9689` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `21.18` n `48` status `ready` deltaP `38.7153` edge `1.5729` maxDD `-2.2802`
- `market_context_high->equity_24h` score `11.6523` n `48` status `ready` deltaP `34.7222` edge `1.3482` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `11.5682` n `48` status `ready` deltaP `29.8611` edge `1.3623` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `5.0117` n `39` status `ready` deltaP `44.9787` edge `0.3689` maxDD `-0.4321`
- `market_context_high->index_24h` score `2.777` n `48` status `ready` deltaP `37.6736` edge `0.1294` maxDD `-0.2963`
- `market_context_high->metal_24h` score `2.4888` n `48` status `ready` deltaP `23.4375` edge `0.2171` maxDD `-1.6753`
- `market_context_high->fx_4h` score `2.411` n `48` status `ready` deltaP `29.5223` edge `0.0254` maxDD `-0.0372`
- `market_context_high->crypto_alt_4h` score `2.2241` n `48` status `ready` deltaP `10.4674` edge `0.202` maxDD `-3.5821`
- `market_context_high->fx_24h` score `2.0372` n `48` status `ready` deltaP `24.6528` edge `0.0426` maxDD `-0.3081`
- `market_context_high->metal_4h` score `1.9041` n `48` status `ready` deltaP `17.2256` edge `0.0661` maxDD `-0.1143`
- `market_context_high->crypto_alt_1h` score `1.7469` n `48` status `ready` deltaP `16.1053` edge `0.0808` maxDD `-2.0741`
- `news_risk_high->metal_4h` score `1.5455` n `39` status `ready` deltaP `20.2705` edge `0.0278` maxDD `-0.0649`
- `news_risk_high->commodity_4h` score `1.028` n `39` status `ready` deltaP `17.6908` edge `0.047` maxDD `-0.3182`
- `news_risk_high->fx_4h` score `0.8673` n `39` status `ready` deltaP `15.4198` edge `0.0041` maxDD `-0.1029`
- `market_context_high->crypto_major_4h` score `0.7608` n `48` status `ready` deltaP `2.0326` edge `0.3495` maxDD `-13.5743`
- `market_context_high->fx_1h` score `0.6431` n `48` status `ready` deltaP `15.0324` edge `0.004` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

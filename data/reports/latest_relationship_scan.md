# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-15T15:22:29.901421+00:00`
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

- `news_risk_high->unknown_4h` score `746.8883` n `39` status `ready` deltaP `2.5211` edge `62.2311` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `725.0867` n `48` status `ready` deltaP `4.5139` edge `60.3938` maxDD `0.0`
- `market_context_high->unknown_4h` score `382.3547` n `48` status `ready` deltaP `10.2134` edge `31.7948` maxDD `0.0`
- `market_context_high->unknown_1h` score `167.7973` n `48` status `ready` deltaP `3.0689` edge `13.9697` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `21.3007` n `48` status `ready` deltaP `38.8889` edge `1.5818` maxDD `-2.2802`
- `market_context_high->equity_24h` score `11.7323` n `48` status `ready` deltaP `34.8958` edge `1.3573` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `11.7059` n `48` status `ready` deltaP `30.0347` edge `1.3788` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `5.0269` n `39` status `ready` deltaP `45.1523` edge `0.3697` maxDD `-0.4321`
- `market_context_high->index_24h` score `2.793` n `48` status `ready` deltaP `37.8472` edge `0.1303` maxDD `-0.2963`
- `market_context_high->metal_24h` score `2.4919` n `48` status `ready` deltaP `23.4375` edge `0.2175` maxDD `-1.6753`
- `market_context_high->fx_4h` score `2.411` n `48` status `ready` deltaP `29.5223` edge `0.0254` maxDD `-0.0372`
- `market_context_high->crypto_alt_4h` score `2.2435` n `48` status `ready` deltaP `10.6199` edge `0.2026` maxDD `-3.5821`
- `market_context_high->fx_24h` score `2.0372` n `48` status `ready` deltaP `24.6528` edge `0.0426` maxDD `-0.3081`
- `market_context_high->metal_4h` score `1.8883` n `48` status `ready` deltaP `17.0732` edge `0.0658` maxDD `-0.1143`
- `market_context_high->crypto_alt_1h` score `1.7541` n `48` status `ready` deltaP `16.1053` edge `0.0814` maxDD `-2.0741`
- `news_risk_high->metal_4h` score `1.5297` n `39` status `ready` deltaP `20.1181` edge `0.0275` maxDD `-0.0649`
- `news_risk_high->commodity_4h` score `1.0185` n `39` status `ready` deltaP `17.5383` edge `0.0468` maxDD `-0.3182`
- `news_risk_high->fx_4h` score `0.8673` n `39` status `ready` deltaP `15.4198` edge `0.0041` maxDD `-0.1029`
- `market_context_high->crypto_major_4h` score `0.7764` n `48` status `ready` deltaP `2.0326` edge `0.3515` maxDD `-13.5743`
- `market_context_high->fx_1h` score `0.6517` n `48` status `ready` deltaP `15.1821` edge `0.0041` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

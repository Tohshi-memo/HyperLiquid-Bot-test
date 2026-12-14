# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T21:07:27.656675+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9066`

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

- `market_context_high->unknown_24h` score `899.4892` n `48` status `ready` deltaP `4.3403` edge `74.9285` maxDD `0.0`
- `news_risk_high->unknown_4h` score `750.7999` n `39` status `ready` deltaP `2.2162` edge `62.5591` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `386.2663` n `48` status `ready` deltaP `9.9085` edge `32.1228` maxDD `0.0`
- `market_context_high->unknown_1h` score `164.3413` n `48` status `ready` deltaP `3.0689` edge `13.6817` maxDD `-0.231`
- `news_risk_high->unknown_24h` score `141.009` n `39` status `ready` deltaP `-3.352` edge `11.7828` maxDD `-0.1095`
- `market_context_high->crypto_alt_24h` score `16.27` n `48` status `ready` deltaP `34.8958` edge `1.1892` maxDD `-2.2802`
- `market_context_high->equity_24h` score `10.7778` n `48` status `ready` deltaP `30.7291` edge `1.2627` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `7.0823` n `48` status `ready` deltaP `21.3541` edge `0.8439` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `4.2217` n `39` status `ready` deltaP `37.1662` edge `0.3197` maxDD `-0.4321`
- `market_context_high->fx_4h` score `2.5923` n `48` status `ready` deltaP `31.504` edge `0.0273` maxDD `-0.0372`
- `market_context_high->index_24h` score `2.3534` n `48` status `ready` deltaP `32.8125` edge `0.1075` maxDD `-0.2963`
- `market_context_high->metal_24h` score `2.3286` n `48` status `ready` deltaP `23.6111` edge `0.1954` maxDD `-1.6753`
- `market_context_high->metal_4h` score `2.315` n `48` status `ready` deltaP `20.4268` edge `0.079` maxDD `-0.1143`
- `news_risk_high->metal_4h` score `1.9564` n `39` status `ready` deltaP `23.4717` edge `0.0407` maxDD `-0.0649`
- `market_context_high->fx_24h` score `1.6818` n `48` status `ready` deltaP `21.875` edge `0.0315` maxDD `-0.3081`
- `market_context_high->crypto_alt_1h` score `1.5359` n `48` status `ready` deltaP `14.9077` edge `0.0712` maxDD `-2.0741`
- `market_context_high->crypto_alt_4h` score `1.3182` n `48` status `ready` deltaP `7.7235` edge `0.1448` maxDD `-3.5821`
- `news_risk_high->fx_4h` score `1.0487` n `39` status `ready` deltaP `17.4015` edge `0.006` maxDD `-0.1029`
- `news_risk_high->commodity_4h` score `0.7855` n `39` status `ready` deltaP `14.9469` edge `0.0342` maxDD `-0.3182`
- `market_context_high->fx_1h` score `0.6719` n `48` status `ready` deltaP `15.4815` edge `0.0047` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

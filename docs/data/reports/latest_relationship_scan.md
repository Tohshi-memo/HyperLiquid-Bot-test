# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T21:22:31.989889+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8901`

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

- `market_context_high->unknown_24h` score `899.5084` n `48` status `ready` deltaP `4.3403` edge `74.9301` maxDD `0.0`
- `news_risk_high->unknown_4h` score `749.6611` n `39` status `ready` deltaP `2.2162` edge `62.4642` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `385.1275` n `48` status `ready` deltaP `9.9085` edge `32.0279` maxDD `0.0`
- `market_context_high->unknown_1h` score `163.9429` n `48` status `ready` deltaP `3.0689` edge `13.6485` maxDD `-0.231`
- `news_risk_high->unknown_24h` score `141.0282` n `39` status `ready` deltaP `-3.352` edge `11.7844` maxDD `-0.1095`
- `market_context_high->crypto_alt_24h` score `16.3451` n `48` status `ready` deltaP `35.0694` edge `1.1943` maxDD `-2.2802`
- `market_context_high->equity_24h` score `10.8765` n `48` status `ready` deltaP `30.9027` edge `1.2742` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `7.1272` n `48` status `ready` deltaP `21.5277` edge `0.8485` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `4.2362` n `39` status `ready` deltaP `37.3398` edge `0.3204` maxDD `-0.4321`
- `market_context_high->fx_4h` score `2.5801` n `48` status `ready` deltaP `31.3516` edge `0.0273` maxDD `-0.0372`
- `market_context_high->index_24h` score `2.3671` n `48` status `ready` deltaP `32.9861` edge `0.1081` maxDD `-0.2963`
- `market_context_high->metal_24h` score `2.3379` n `48` status `ready` deltaP `23.6111` edge `0.1966` maxDD `-1.6753`
- `market_context_high->metal_4h` score `2.315` n `48` status `ready` deltaP `20.4268` edge `0.079` maxDD `-0.1143`
- `news_risk_high->metal_4h` score `1.9564` n `39` status `ready` deltaP `23.4717` edge `0.0407` maxDD `-0.0649`
- `market_context_high->fx_24h` score `1.7017` n `48` status `ready` deltaP `22.0486` edge `0.032` maxDD `-0.3081`
- `market_context_high->crypto_alt_1h` score `1.5563` n `48` status `ready` deltaP `15.0574` edge `0.0719` maxDD `-2.0741`
- `market_context_high->crypto_alt_4h` score `1.3254` n `48` status `ready` deltaP `7.7235` edge `0.1454` maxDD `-3.5821`
- `news_risk_high->fx_4h` score `1.0365` n `39` status `ready` deltaP `17.2491` edge `0.006` maxDD `-0.1029`
- `news_risk_high->commodity_4h` score `0.7847` n `39` status `ready` deltaP `14.9469` edge `0.0341` maxDD `-0.3182`
- `market_context_high->fx_1h` score `0.6719` n `48` status `ready` deltaP `15.4815` edge `0.0047` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

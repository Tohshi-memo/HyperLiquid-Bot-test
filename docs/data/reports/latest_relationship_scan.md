# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T21:52:30.253755+00:00`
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

- `market_context_high->unknown_24h` score `900.0304` n `48` status `ready` deltaP `4.3403` edge `74.9736` maxDD `0.0`
- `news_risk_high->unknown_4h` score `749.6957` n `39` status `ready` deltaP `2.0638` edge `62.4681` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `385.1621` n `48` status `ready` deltaP `9.7561` edge `32.0318` maxDD `0.0`
- `market_context_high->unknown_1h` score `163.8541` n `48` status `ready` deltaP `3.0689` edge `13.6411` maxDD `-0.231`
- `news_risk_high->unknown_24h` score `141.5502` n `39` status `ready` deltaP `-3.352` edge `11.8279` maxDD `-0.1095`
- `market_context_high->crypto_alt_24h` score `16.4809` n `48` status `ready` deltaP `35.4167` edge `1.2033` maxDD `-2.2802`
- `market_context_high->equity_24h` score `10.9679` n `48` status `ready` deltaP `31.25` edge `1.2836` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `7.2116` n `48` status `ready` deltaP `21.875` edge `0.857` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `4.2659` n `39` status `ready` deltaP `37.687` edge `0.3219` maxDD `-0.4321`
- `market_context_high->fx_4h` score `2.5801` n `48` status `ready` deltaP `31.3516` edge `0.0273` maxDD `-0.0372`
- `market_context_high->index_24h` score `2.3937` n `48` status `ready` deltaP `33.3333` edge `0.1092` maxDD `-0.2963`
- `market_context_high->metal_24h` score `2.3559` n `48` status `ready` deltaP `23.6111` edge `0.1989` maxDD `-1.6753`
- `market_context_high->metal_4h` score `2.3442` n `48` status `ready` deltaP `20.7317` edge `0.0794` maxDD `-0.1143`
- `news_risk_high->metal_4h` score `1.9856` n `39` status `ready` deltaP `23.7766` edge `0.0411` maxDD `-0.0649`
- `market_context_high->fx_24h` score `1.7403` n `48` status `ready` deltaP `22.3959` edge `0.0329` maxDD `-0.3081`
- `market_context_high->crypto_alt_1h` score `1.5527` n `48` status `ready` deltaP `15.0574` edge `0.0716` maxDD `-2.0741`
- `market_context_high->crypto_alt_4h` score `1.341` n `48` status `ready` deltaP `7.7235` edge `0.1467` maxDD `-3.5821`
- `news_risk_high->fx_4h` score `1.0365` n `39` status `ready` deltaP `17.2491` edge `0.006` maxDD `-0.1029`
- `news_risk_high->commodity_4h` score `0.7847` n `39` status `ready` deltaP `14.9469` edge `0.0341` maxDD `-0.3182`
- `market_context_high->fx_1h` score `0.6875` n `48` status `ready` deltaP `15.7809` edge `0.0047` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

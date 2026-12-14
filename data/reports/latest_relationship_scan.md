# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T20:37:27.388856+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9261`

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

- `market_context_high->unknown_24h` score `897.8752` n `48` status `ready` deltaP `4.3403` edge `74.794` maxDD `0.0`
- `news_risk_high->unknown_4h` score `751.3111` n `39` status `ready` deltaP `2.2162` edge `62.6017` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `386.7775` n `48` status `ready` deltaP `9.9085` edge `32.1654` maxDD `0.0`
- `market_context_high->unknown_1h` score `161.6353` n `48` status `ready` deltaP `3.0689` edge `13.4562` maxDD `-0.231`
- `news_risk_high->unknown_24h` score `139.395` n `39` status `ready` deltaP `-3.352` edge `11.6483` maxDD `-0.1095`
- `market_context_high->crypto_alt_24h` score `16.1007` n `48` status `ready` deltaP `34.5486` edge `1.1774` maxDD `-2.2802`
- `market_context_high->equity_24h` score `10.5717` n `48` status `ready` deltaP `30.3819` edge `1.2386` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `6.9886` n `48` status `ready` deltaP `21.0069` edge `0.8342` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `4.1943` n `39` status `ready` deltaP `36.8189` edge `0.3185` maxDD `-0.4321`
- `market_context_high->fx_4h` score `2.6057` n `48` status `ready` deltaP `31.6565` edge `0.0274` maxDD `-0.0372`
- `market_context_high->index_24h` score `2.3252` n `48` status `ready` deltaP `32.4653` edge `0.1062` maxDD `-0.2963`
- `market_context_high->metal_4h` score `2.315` n `48` status `ready` deltaP `20.4268` edge `0.079` maxDD `-0.1143`
- `market_context_high->metal_24h` score `2.3098` n `48` status `ready` deltaP `23.6111` edge `0.193` maxDD `-1.6753`
- `news_risk_high->metal_4h` score `1.9564` n `39` status `ready` deltaP `23.4717` edge `0.0407` maxDD `-0.0649`
- `market_context_high->fx_24h` score `1.6432` n `48` status `ready` deltaP `21.5278` edge `0.0306` maxDD `-0.3081`
- `market_context_high->crypto_alt_1h` score `1.4687` n `48` status `ready` deltaP `14.6083` edge `0.0676` maxDD `-2.0741`
- `market_context_high->crypto_alt_4h` score `1.2772` n `48` status `ready` deltaP `7.5711` edge `0.1424` maxDD `-3.5821`
- `news_risk_high->fx_4h` score `1.0621` n `39` status `ready` deltaP `17.554` edge `0.0061` maxDD `-0.1029`
- `news_risk_high->commodity_4h` score `0.7957` n `39` status `ready` deltaP `15.0993` edge `0.0345` maxDD `-0.3182`
- `market_context_high->fx_1h` score `0.6797` n `48` status `ready` deltaP `15.6312` edge `0.0047` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

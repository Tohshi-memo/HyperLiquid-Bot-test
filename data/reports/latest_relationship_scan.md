# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T06:37:40.431618+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8553`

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

- `news_risk_high->unknown_4h` score `757.4777` n `39` status `ready` deltaP `2.0638` edge `63.1166` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `753.2065` n `38` status `ready` deltaP `4.8611` edge `62.7348` maxDD `0.0`
- `market_context_high->unknown_4h` score `473.4281` n `38` status `ready` deltaP `9.7561` edge `39.3873` maxDD `0.0`
- `market_context_high->unknown_1h` score `255.6763` n `38` status `ready` deltaP `5.1923` edge `21.2788` maxDD `-0.231`
- `news_risk_high->unknown_24h` score `34.3203` n `39` status `ready` deltaP `-2.8312` edge `2.8886` maxDD `-0.1095`
- `market_context_high->crypto_alt_24h` score `19.7015` n `38` status `ready` deltaP `37.0797` edge `1.4606` maxDD `-2.2802`
- `market_context_high->equity_24h` score `11.5222` n `38` status `ready` deltaP `40.1407` edge `1.2954` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `11.2513` n `38` status `ready` deltaP `31.6429` edge `1.3098` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `4.959` n `39` status `ready` deltaP `43.5898` edge `0.3714` maxDD `-0.4321`
- `market_context_high->index_24h` score `3.1657` n `38` status `ready` deltaP `43.0647` edge `0.1433` maxDD `-0.2963`
- `market_context_high->crypto_alt_1h` score `2.3791` n `38` status `ready` deltaP `22.9121` edge `0.0881` maxDD `-2.0741`
- `market_context_high->fx_4h` score `2.0765` n `38` status `ready` deltaP `26.6608` edge `0.0166` maxDD `-0.0372`
- `market_context_high->metal_24h` score `1.9056` n `38` status `ready` deltaP `15.7621` edge `0.1935` maxDD `-1.6753`
- `news_risk_high->metal_4h` score `1.6083` n `39` status `ready` deltaP `20.5754` edge `0.031` maxDD `-0.0649`
- `market_context_high->metal_4h` score `1.223` n `38` status `ready` deltaP `17.2016` edge `0.0643` maxDD `-0.108`
- `market_context_high->commodity_24h` score `1.1697` n `38` status `ready` deltaP `21.9299` edge `0.1527` maxDD `-7.248`
- `news_risk_high->fx_4h` score `0.9833` n `39` status `ready` deltaP `16.9442` edge `0.0036` maxDD `-0.1029`
- `market_context_high->fx_24h` score `0.9549` n `38` status `ready` deltaP `15.5336` edge `0.0132` maxDD `-0.3081`
- `news_risk_high->commodity_4h` score `0.8732` n `39` status `ready` deltaP `15.4042` edge `0.0424` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.4298` n `39` status `ready` deltaP `11.0702` edge `0.007` maxDD `-0.056`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

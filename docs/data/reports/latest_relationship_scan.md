# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T05:37:30.223224+00:00`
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

- `market_context_high->unknown_24h` score `837.2245` n `42` status `ready` deltaP `4.8611` edge `69.7363` maxDD `0.0`
- `news_risk_high->unknown_4h` score `752.2241` n `39` status `ready` deltaP `2.0638` edge `62.6788` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `455.0129` n `42` status `ready` deltaP `9.7561` edge `37.8527` maxDD `0.0`
- `market_context_high->unknown_1h` score `228.4031` n `42` status `ready` deltaP `1.7323` edge `19.0291` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `21.3616` n `42` status `ready` deltaP `39.3353` edge `1.5839` maxDD `-2.2802`
- `news_risk_high->unknown_24h` score `15.0087` n `39` status `ready` deltaP `-2.8312` edge `1.2793` maxDD `-0.1095`
- `market_context_high->crypto_major_24h` score `12.9438` n `42` status `ready` deltaP `34.3998` edge `1.5084` maxDD `-4.5951`
- `market_context_high->equity_24h` score `12.7028` n `42` status `ready` deltaP `41.3938` edge `1.4384` maxDD `-5.197`
- `news_risk_high->commodity_24h` score `4.9613` n `39` status `ready` deltaP `43.5898` edge `0.3717` maxDD `-0.4321`
- `market_context_high->index_24h` score `3.264` n `42` status `ready` deltaP `43.874` edge `0.1505` maxDD `-0.2963`
- `market_context_high->fx_4h` score `2.2217` n `42` status `ready` deltaP `28.0561` edge `0.0194` maxDD `-0.0372`
- `market_context_high->metal_4h` score `2.2121` n `42` status `ready` deltaP `20.2091` edge `0.0718` maxDD `-0.108`
- `market_context_high->metal_24h` score `2.1448` n `42` status `ready` deltaP `18.5764` edge `0.2054` maxDD `-1.6753`
- `market_context_high->crypto_alt_1h` score `2.0314` n `42` status `ready` deltaP `18.627` edge `0.0877` maxDD `-2.0741`
- `news_risk_high->metal_4h` score `1.6047` n `39` status `ready` deltaP `20.5754` edge `0.0307` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `0.9249` n `39` status `ready` deltaP `16.3345` edge `0.0028` maxDD `-0.1029`
- `market_context_high->fx_24h` score `0.8846` n `42` status `ready` deltaP `19.5437` edge `0.0203` maxDD `-0.3081`
- `news_risk_high->commodity_4h` score `0.881` n `39` status `ready` deltaP `15.4042` edge `0.0434` maxDD `-0.3182`
- `market_context_high->fx_1h` score `0.6229` n `42` status `ready` deltaP `14.7348` edge `0.0034` maxDD `-0.0747`
- `market_context_high->commodity_24h` score `0.5353` n `42` status `ready` deltaP `16.6667` edge `0.1376` maxDD `-8.4066`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

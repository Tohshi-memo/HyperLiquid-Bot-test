# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T05:22:23.339190+00:00`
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

- `market_context_high->unknown_24h` score `823.0873` n `43` status `ready` deltaP `4.8611` edge `68.5582` maxDD `0.0`
- `news_risk_high->unknown_4h` score `752.1185` n `39` status `ready` deltaP `2.0638` edge `62.67` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `433.7957` n `43` status `ready` deltaP `9.7561` edge `36.0846` maxDD `0.0`
- `market_context_high->unknown_1h` score `218.6845` n `43` status `ready` deltaP `2.0645` edge `18.217` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `21.7699` n `43` status `ready` deltaP `39.8337` edge `1.6146` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `13.353` n `43` status `ready` deltaP `35.0089` edge `1.5568` maxDD `-4.5951`
- `market_context_high->equity_24h` score `13.0136` n `43` status `ready` deltaP `41.6707` edge `1.4764` maxDD `-5.197`
- `news_risk_high->unknown_24h` score `12.7743` n `39` status `ready` deltaP `-2.8312` edge `1.0931` maxDD `-0.1095`
- `news_risk_high->commodity_24h` score `4.9621` n `39` status `ready` deltaP `43.5898` edge `0.3718` maxDD `-0.4321`
- `market_context_high->index_24h` score `3.2886` n `43` status `ready` deltaP `44.0326` edge `0.1526` maxDD `-0.2963`
- `market_context_high->metal_4h` score `2.2833` n `43` status `ready` deltaP `20.8735` edge `0.0733` maxDD `-0.108`
- `market_context_high->fx_4h` score `2.2557` n `43` status `ready` deltaP `28.3465` edge `0.0203` maxDD `-0.0372`
- `market_context_high->metal_24h` score `2.2334` n `43` status `ready` deltaP `19.3516` edge `0.2116` maxDD `-1.6753`
- `market_context_high->crypto_alt_1h` score `2.1327` n `43` status `ready` deltaP `19.3079` edge `0.0916` maxDD `-2.0741`
- `news_risk_high->metal_4h` score `1.6059` n `39` status `ready` deltaP `20.5754` edge `0.0308` maxDD `-0.0649`
- `market_context_high->fx_24h` score `0.947` n `43` status `ready` deltaP `20.4296` edge `0.0224` maxDD `-0.3081`
- `news_risk_high->fx_4h` score `0.9103` n `39` status `ready` deltaP `16.182` edge `0.0026` maxDD `-0.1029`
- `news_risk_high->commodity_4h` score `0.8818` n `39` status `ready` deltaP `15.4042` edge `0.0435` maxDD `-0.3182`
- `market_context_high->fx_1h` score `0.6693` n `43` status `ready` deltaP `15.5654` edge `0.0038` maxDD `-0.0747`
- `market_context_high->crypto_alt_4h` score `0.4828` n `43` status `ready` deltaP `3.0665` edge `0.1279` maxDD `-3.5821`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

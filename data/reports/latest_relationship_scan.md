# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-15T02:22:27.719021+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8829`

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

- `market_context_high->unknown_24h` score `851.8271` n `48` status `ready` deltaP `4.5139` edge `70.9555` maxDD `0.0`
- `news_risk_high->unknown_4h` score `749.8579` n `39` status `ready` deltaP `2.2162` edge `62.4806` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `385.3243` n `48` status `ready` deltaP `9.9085` edge `32.0443` maxDD `0.0`
- `market_context_high->unknown_1h` score `161.3244` n `48` status `ready` deltaP `3.3683` edge `13.4283` maxDD `-0.231`
- `news_risk_high->unknown_24h` score `93.3469` n `39` status `ready` deltaP `-3.1784` edge `7.8098` maxDD `-0.1095`
- `market_context_high->crypto_alt_24h` score `18.2237` n `48` status `ready` deltaP `38.5417` edge `1.3277` maxDD `-2.2802`
- `market_context_high->equity_24h` score `11.6853` n `48` status `ready` deltaP `34.2014` edge `1.3559` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `8.2259` n `48` status `ready` deltaP `24.1319` edge `0.972` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `4.561` n `39` status `ready` deltaP `40.812` edge `0.3389` maxDD `-0.4321`
- `market_context_high->fx_4h` score `2.6373` n `48` status `ready` deltaP `31.9613` edge `0.028` maxDD `-0.0372`
- `market_context_high->index_24h` score `2.6365` n `48` status `ready` deltaP `36.4583` edge `0.1195` maxDD `-0.2963`
- `market_context_high->metal_24h` score `2.4892` n `48` status `ready` deltaP `23.6111` edge `0.216` maxDD `-1.6753`
- `market_context_high->metal_4h` score `2.473` n `48` status `ready` deltaP `21.9512` edge `0.082` maxDD `-0.1143`
- `market_context_high->crypto_alt_4h` score `2.2847` n `48` status `ready` deltaP `10.0101` edge `0.2101` maxDD `-3.5821`
- `news_risk_high->metal_4h` score `2.1144` n `39` status `ready` deltaP `24.9961` edge `0.0437` maxDD `-0.0649`
- `market_context_high->fx_24h` score `2.0036` n `48` status `ready` deltaP `24.6528` edge `0.0398` maxDD `-0.3081`
- `market_context_high->crypto_alt_1h` score `1.7158` n `48` status `ready` deltaP `15.5065` edge `0.0822` maxDD `-2.0741`
- `news_risk_high->fx_4h` score `1.0937` n `39` status `ready` deltaP `17.8588` edge `0.0067` maxDD `-0.1029`
- `news_risk_high->commodity_4h` score `0.9141` n `39` status `ready` deltaP `16.7762` edge `0.0385` maxDD `-0.3182`
- `market_context_high->crypto_major_4h` score `0.8939` n `48` status `ready` deltaP `1.7277` edge `0.3686` maxDD `-13.5743`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

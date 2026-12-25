# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-25T23:37:36.609885+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `11847`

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

- `news_risk_high->unknown_1h` score `44.3676` n `42` status `ready` deltaP `-3.3148` edge `3.747` maxDD `-1.2083`
- `news_risk_high->crypto_major_4h` score `4.6089` n `39` status `ready` deltaP `27.1733` edge `0.2609` maxDD `-2.9719`
- `news_risk_high->crypto_alt_4h` score `3.1035` n `39` status `ready` deltaP `18.7735` edge `0.2059` maxDD `-3.461`
- `news_risk_high->metal_4h` score `1.8923` n `39` status `ready` deltaP `27.0208` edge `0.0072` maxDD `-0.0384`
- `news_risk_high->commodity_4h` score `1.7336` n `39` status `ready` deltaP `21.7246` edge `0.0359` maxDD `-0.2346`
- `news_risk_high->fx_1h` score `0.7755` n `42` status `ready` deltaP `13.2521` edge `0.0021` maxDD `-0.0655`
- `news_risk_high->crypto_alt_1h` score `0.6611` n `42` status `ready` deltaP `8.6256` edge `0.048` maxDD `-1.3663`
- `news_risk_high->metal_1h` score `0.6028` n `42` status `ready` deltaP `10.6929` edge `0.0003` maxDD `-0.0414`
- `news_risk_high->fx_4h` score `0.4885` n `39` status `ready` deltaP `18.0387` edge `0.0003` maxDD `-0.3012`
- `market_context_high->metal_24h` score `0.3804` n `139` status `ready` deltaP `12.1043` edge `0.0588` maxDD `-3.6233`
- `news_risk_high->crypto_major_1h` score `0.1368` n `42` status `ready` deltaP `6.6795` edge `0.0297` maxDD `-2.3599`
- `market_context_high->metal_1h` score `-0.3673` n `139` status `ready` deltaP `3.9612` edge `0.0052` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.4608` n `139` status `ready` deltaP `1.8858` edge `0.0007` maxDD `-0.7879`
- `market_context_high->fx_1h` score `-0.5011` n `139` status `ready` deltaP `1.707` edge `-0.002` maxDD `-0.4246`
- `market_context_high->index_24h` score `-0.5399` n `139` status `ready` deltaP `8.3239` edge `0.0274` maxDD `-1.5022`
- `market_context_high->commodity_4h` score `-0.582` n `139` status `ready` deltaP `8.7011` edge `-0.0017` maxDD `-2.8067`
- `market_context_high->index_4h` score `-0.956` n `139` status `ready` deltaP `-3.4754` edge `0.0083` maxDD `-0.9491`
- `market_context_high->commodity_1h` score `-1.0613` n `139` status `ready` deltaP `-2.9133` edge `-0.0101` maxDD `-2.19`
- `market_context_high->metal_4h` score `-1.0794` n `139` status `ready` deltaP `-1.7931` edge `0.0069` maxDD `-2.3332`
- `market_context_high->equity_24h` score `-1.558` n `139` status `ready` deltaP `4.5372` edge `0.2997` maxDD `-23.0422`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

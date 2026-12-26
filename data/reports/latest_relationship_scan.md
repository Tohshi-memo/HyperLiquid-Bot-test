# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T14:52:32.772208+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12562`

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

- `news_risk_high->unknown_24h` score `1084.4142` n `32` status `ready` deltaP `9.5321` edge `90.3043` maxDD `0.0`
- `news_risk_high->unknown_1h` score `20.8465` n `74` status `ready` deltaP `-3.5078` edge `1.7882` maxDD `-1.2083`
- `news_risk_high->commodity_24h` score `4.4719` n `32` status `ready` deltaP `41.5836` edge `0.1077` maxDD `-0.3143`
- `news_risk_high->metal_24h` score `3.2891` n `32` status `ready` deltaP `43.1542` edge `-0.0136` maxDD `0.0`
- `news_risk_high->fx_24h` score `2.6075` n `32` status `ready` deltaP `32.8964` edge `0.0233` maxDD `-0.0254`
- `news_risk_high->metal_4h` score `0.7495` n `69` status `ready` deltaP `20.9416` edge `-0.0003` maxDD `-0.4576`
- `news_risk_high->fx_1h` score `0.5886` n `74` status `ready` deltaP `10.9605` edge `0.0018` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.3128` n `69` status `ready` deltaP `14.2254` edge `0.0032` maxDD `-0.3012`
- `news_risk_high->metal_1h` score `0.1749` n `74` status `ready` deltaP `7.218` edge `-0.0021` maxDD `-0.221`
- `market_context_high->index_24h` score `-0.084` n `133` status `ready` deltaP `12.4262` edge `0.0309` maxDD `-1.2945`
- `market_context_high->metal_24h` score `-0.1443` n `133` status `ready` deltaP `5.5602` edge `0.0587` maxDD `-3.6233`
- `news_risk_high->index_1h` score `-0.2383` n `74` status `ready` deltaP `-0.3075` edge `-0.0013` maxDD `-0.1763`
- `news_risk_high->crypto_alt_1h` score `-0.2889` n `74` status `ready` deltaP `4.8026` edge `0.0295` maxDD `-3.8849`
- `market_context_high->metal_1h` score `-0.3034` n `133` status `ready` deltaP `5.0538` edge `0.0061` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.4898` n `133` status `ready` deltaP `1.2674` edge `0.0009` maxDD `-0.7718`
- `market_context_high->commodity_4h` score `-0.5648` n `133` status `ready` deltaP `9.0753` edge `-0.002` maxDD `-2.8067`
- `news_risk_high->crypto_major_1h` score `-0.6699` n `74` status `ready` deltaP `1.8086` edge `-0.0029` maxDD `-5.2699`
- `market_context_high->equity_24h` score `-0.6827` n `133` status `ready` deltaP `8.3254` edge `0.3298` maxDD `-20.4928`
- `market_context_high->fx_1h` score `-0.7207` n `133` status `ready` deltaP `-0.9781` edge `-0.0024` maxDD `-0.4246`
- `market_context_high->index_4h` score `-0.826` n `133` status `ready` deltaP `-1.2802` edge `0.0095` maxDD `-0.8822`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

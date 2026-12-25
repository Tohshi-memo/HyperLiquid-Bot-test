# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-25T09:22:26.660710+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10737`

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

- `news_risk_high->unknown_1h` score `58.1129` n `32` status `ready` deltaP `0.5614` edge `4.8666` maxDD `-1.2083`
- `news_risk_high->fx_1h` score `0.8663` n `32` status `ready` deltaP `18.1512` edge `0.0028` maxDD `-0.0197`
- `news_risk_high->metal_1h` score `0.7698` n `32` status `ready` deltaP `12.7807` edge `0.0003` maxDD `-0.0414`
- `market_context_high->metal_24h` score `0.1043` n `140` status `ready` deltaP `10.3021` edge `0.0478` maxDD `-3.6233`
- `news_risk_high->crypto_alt_1h` score `0.0286` n `32` status `ready` deltaP `5.2021` edge `0.0194` maxDD `-1.3663`
- `news_risk_high->crypto_major_1h` score `-0.2736` n `32` status `ready` deltaP `5.6325` edge `-0.0098` maxDD `-2.3599`
- `market_context_high->metal_1h` score `-0.3536` n `140` status `ready` deltaP `4.2986` edge `0.0047` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.4444` n `140` status `ready` deltaP `2.3952` edge `-0.0006` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.6388` n `140` status `ready` deltaP `7.8789` edge `-0.0035` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.6868` n `140` status `ready` deltaP `-0.5988` edge `-0.0021` maxDD `-0.4246`
- `news_risk_high->commodity_1h` score `-0.994` n `32` status `ready` deltaP `-10.3855` edge `-0.0044` maxDD `-0.3036`
- `market_context_high->commodity_1h` score `-1.0103` n `140` status `ready` deltaP `-1.9034` edge `-0.0103` maxDD `-2.19`
- `market_context_high->metal_4h` score `-1.0402` n `140` status `ready` deltaP `-0.5445` edge `0.0036` maxDD `-2.3332`
- `market_context_high->index_4h` score `-1.0802` n `140` status `ready` deltaP `-5.0392` edge `0.0028` maxDD `-0.9491`
- `market_context_high->index_24h` score `-1.1258` n `140` status `ready` deltaP `-0.3491` edge `0.0101` maxDD `-1.5022`
- `market_context_high->fx_4h` score `-1.6463` n `140` status `ready` deltaP `-0.1045` edge `-0.0022` maxDD `-1.0771`
- `news_risk_high->index_1h` score `-2.468` n `32` status `ready` deltaP `-25.7298` edge `-0.0068` maxDD `-0.1866`
- `market_context_high->equity_4h` score `-2.5533` n `140` status `ready` deltaP `-8.4582` edge `-0.0137` maxDD `-12.5811`
- `news_risk_high->equity_1h` score `-2.6862` n `32` status `ready` deltaP `-17.8705` edge `-0.0486` maxDD `-1.156`
- `market_context_high->equity_1h` score `-2.8419` n `140` status `ready` deltaP `-4.3884` edge `-0.0262` maxDD `-9.1761`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

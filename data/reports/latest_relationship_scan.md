# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-01T00:07:29.084607+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8264`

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

- `market_context_high->unknown_4h` score `18.0833` n `103` status `ready` deltaP `1.412` edge `1.5042` maxDD `-0.2001`
- `market_context_high->equity_24h` score `2.5735` n `85` status `ready` deltaP `12.6185` edge `0.15` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `2.003` n `85` status `ready` deltaP `26.2357` edge `0.031` maxDD `-1.4525`
- `market_context_high->index_24h` score `0.6248` n `85` status `ready` deltaP `10.0143` edge `0.038` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.3075` n `114` status `ready` deltaP `10.1192` edge `0.0003` maxDD `-0.2674`
- `market_context_high->fx_24h` score `-0.4933` n `85` status `ready` deltaP `8.4396` edge `0.0061` maxDD `-3.0489`
- `market_context_high->fx_4h` score `-0.4977` n `103` status `ready` deltaP `1.9935` edge `-0.0061` maxDD `-1.3462`
- `market_context_high->index_1h` score `-0.5704` n `114` status `ready` deltaP `-2.973` edge `-0.0021` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.7466` n `114` status `ready` deltaP `-4.365` edge `-0.0039` maxDD `-1.0176`
- `market_context_high->commodity_1h` score `-0.8043` n `114` status `ready` deltaP `-1.1976` edge `-0.0029` maxDD `-1.1581`
- `market_context_high->equity_1h` score `-0.9267` n `114` status `ready` deltaP `-1.581` edge `-0.0152` maxDD `-3.7783`
- `market_context_high->equity_4h` score `-1.1346` n `103` status `ready` deltaP `-1.6487` edge `0.0692` maxDD `-6.9605`
- `market_context_high->metal_4h` score `-1.2835` n `103` status `ready` deltaP `-4.1766` edge `-0.0008` maxDD `-0.932`
- `market_context_high->crypto_major_4h` score `-1.4499` n `103` status `ready` deltaP `7.5939` edge `0.2406` maxDD `-24.836`
- `market_context_high->commodity_4h` score `-1.6103` n `103` status `ready` deltaP `-14.5912` edge `0.0254` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.6532` n `114` status `ready` deltaP `-6.0327` edge `0.0271` maxDD `-13.2394`
- `market_context_high->index_4h` score `-1.7828` n `103` status `ready` deltaP `-9.0546` edge `0.0066` maxDD `-0.984`
- `market_context_high->metal_24h` score `-2.1194` n `85` status `ready` deltaP `-2.2304` edge `-0.1318` maxDD `-3.0034`
- `market_context_high->crypto_alt_1h` score `-2.7625` n `114` status `ready` deltaP `-8.4305` edge `-0.0416` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-7.5803` n `103` status `ready` deltaP `-7.2016` edge `-0.1245` maxDD `-52.6129`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T02:07:28.230320+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `11974`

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

- `news_risk_high->unknown_1h` score `13.4142` n `52` status `ready` deltaP `-0.9673` edge `1.1519` maxDD `-1.2083`
- `news_risk_high->crypto_major_4h` score `4.2936` n `40` status `ready` deltaP `25.2744` edge `0.2571` maxDD `-3.4236`
- `news_risk_high->crypto_alt_4h` score `3.2995` n `40` status `ready` deltaP `19.5427` edge `0.2171` maxDD `-3.461`
- `news_risk_high->metal_4h` score `1.8368` n `40` status `ready` deltaP `26.3415` edge `0.0071` maxDD `-0.0384`
- `news_risk_high->crypto_alt_1h` score `1.5871` n `52` status `ready` deltaP `14.6361` edge `0.0851` maxDD `-1.3663`
- `news_risk_high->commodity_4h` score `1.5744` n `40` status `ready` deltaP `20.2744` edge `0.0323` maxDD `-0.2346`
- `news_risk_high->fx_1h` score `0.9001` n `52` status `ready` deltaP `14.8088` edge `0.0021` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.5342` n `40` status `ready` deltaP `18.872` edge `0.0006` maxDD `-0.3012`
- `market_context_high->metal_24h` score `0.3768` n `139` status `ready` deltaP `12.1043` edge `0.0585` maxDD `-3.6233`
- `news_risk_high->metal_1h` score `0.2486` n `52` status `ready` deltaP `8.6942` edge `-0.0025` maxDD `-0.221`
- `news_risk_high->crypto_major_1h` score `0.0442` n `52` status `ready` deltaP `5.4468` edge `0.0302` maxDD `-2.3599`
- `market_context_high->metal_1h` score `-0.3252` n `139` status `ready` deltaP `4.7097` edge `0.0056` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.4444` n `139` status `ready` deltaP `2.1852` edge `0.0008` maxDD `-0.7879`
- `market_context_high->index_24h` score `-0.451` n `139` status `ready` deltaP `9.8837` edge `0.0284` maxDD `-1.5022`
- `market_context_high->fx_1h` score `-0.5011` n `139` status `ready` deltaP `1.707` edge `-0.002` maxDD `-0.4246`
- `market_context_high->commodity_4h` score `-0.5733` n `139` status `ready` deltaP `8.8535` edge `-0.0016` maxDD `-2.8067`
- `market_context_high->index_4h` score `-0.9307` n `139` status `ready` deltaP `-3.0181` edge `0.0085` maxDD `-0.9491`
- `market_context_high->metal_4h` score `-0.9995` n `139` status `ready` deltaP `-0.4211` edge `0.008` maxDD `-2.3332`
- `market_context_high->commodity_1h` score `-1.0527` n `139` status `ready` deltaP `-2.7636` edge `-0.01` maxDD `-2.19`
- `news_risk_high->equity_4h` score `-1.3596` n `40` status `ready` deltaP `-9.2378` edge `-0.0159` maxDD `-1.7453`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

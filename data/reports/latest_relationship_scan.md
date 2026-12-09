# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-09T14:52:31.671919+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `104`

- Symbol pattern count: `9330`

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

- `news_risk_high->crypto_major_24h` score `89.9891` n `50` status `ready` deltaP `55.0208` edge `7.2909` maxDD `-11.3557`
- `news_risk_high->crypto_alt_24h` score `73.3737` n `50` status `ready` deltaP `47.8264` edge `5.8246` maxDD `-1.9841`
- `market_context_high->crypto_major_4h` score `23.3807` n `31` status `ready` deltaP `53.3537` edge `1.5927` maxDD `0.0`
- `news_risk_high->equity_24h` score `19.9929` n `50` status `ready` deltaP `46.2569` edge `1.3749` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.8021` n `50` status `ready` deltaP `31.3537` edge `1.0835` maxDD `-3.3878`
- `news_risk_high->crypto_alt_4h` score `11.6371` n `50` status `ready` deltaP `31.6768` edge `0.8382` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `11.0599` n `31` status `ready` deltaP `32.322` edge `0.7569` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.2788` n `50` status `ready` deltaP `40.2292` edge `0.3873` maxDD `-0.5806`
- `news_risk_high->index_24h` score `6.0912` n `50` status `ready` deltaP `51.7222` edge `0.177` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.8871` n `50` status `ready` deltaP `51.125` edge `0.154` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `5.1788` n `31` status `ready` deltaP `17.5101` edge `0.3435` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.1794` n `50` status `ready` deltaP `44.9756` edge `0.0727` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.7215` n `50` status `ready` deltaP `10.994` edge `0.2819` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.3756` n `50` status `ready` deltaP `30.189` edge `0.015` maxDD `-0.1304`
- `market_context_high->equity_4h` score `1.9571` n `31` status `ready` deltaP `16.3454` edge `0.1065` maxDD `-1.8569`
- `market_context_high->fx_4h` score `1.8687` n `31` status `ready` deltaP `23.6084` edge `0.0295` maxDD `-0.1598`
- `news_risk_high->equity_4h` score `1.7719` n `50` status `ready` deltaP `7.8293` edge `0.1542` maxDD `-1.3657`
- `news_risk_high->crypto_alt_1h` score `1.7268` n `50` status `ready` deltaP `7.4431` edge `0.1906` maxDD `-6.039`
- `market_context_high->index_4h` score `1.6841` n `31` status `ready` deltaP `20.6382` edge `0.021` maxDD `-0.1266`
- `news_risk_high->metal_4h` score `1.5246` n `50` status `ready` deltaP `22.0366` edge `0.0151` maxDD `-0.1305`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

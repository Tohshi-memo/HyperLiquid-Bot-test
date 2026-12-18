# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T22:37:37.087927+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5303`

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

- `news_risk_high->unknown_4h` score `963.1069` n `39` status `ready` deltaP `8.8983` edge `80.2068` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `570.6917` n `36` status `ready` deltaP `6.0659` edge `47.5172` maxDD `0.0`
- `news_risk_high->unknown_24h` score `272.9282` n `39` status `ready` deltaP `-1.6264` edge `22.7646` maxDD `-0.1125`
- `market_context_high->unknown_1h` score `258.1621` n `37` status `ready` deltaP `6.8377` edge `21.4871` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `52.0587` n `39` status `ready` deltaP `10.2334` edge `4.2871` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `8.1403` n `36` status `ready` deltaP `18.6693` edge `0.6199` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `5.9336` n `36` status `ready` deltaP `16.0504` edge `0.4956` maxDD `-6.9842`
- `market_context_high->crypto_alt_1h` score `2.6205` n `37` status `ready` deltaP `27.6218` edge `0.0553` maxDD `-0.6858`
- `market_context_high->equity_24h` score `2.4933` n `36` status `ready` deltaP `20.0799` edge `0.1591` maxDD `-5.1486`
- `market_context_high->index_24h` score `2.4055` n `36` status `ready` deltaP `26.8342` edge `0.0461` maxDD `-0.2963`
- `market_context_high->metal_24h` score `2.3716` n `36` status `ready` deltaP `20.3976` edge `0.1035` maxDD `-1.6814`
- `market_context_high->commodity_24h` score `2.3158` n `36` status `ready` deltaP `20.0655` edge `0.0969` maxDD `-1.348`
- `market_context_high->commodity_1h` score `1.3473` n `37` status `ready` deltaP `16.0706` edge `0.0269` maxDD `-0.4077`
- `news_risk_high->metal_4h` score `1.2442` n `39` status `ready` deltaP `18.9791` edge `0.0113` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.0059` n `36` status `ready` deltaP `7.9909` edge `0.0627` maxDD `-0.2387`
- `news_risk_high->fx_4h` score `0.8579` n `39` status `ready` deltaP `15.1973` edge `0.0048` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `0.6282` n `39` status `ready` deltaP `19.2108` edge `-0.0213` maxDD `-0.4321`
- `news_risk_high->metal_1h` score `0.2662` n `39` status `ready` deltaP `8.675` edge `0.002` maxDD `-0.056`
- `news_risk_high->commodity_4h` score `-0.2005` n `39` status `ready` deltaP `3.2901` edge `-0.0145` maxDD `-0.3182`
- `market_context_high->equity_4h` score `-0.209` n `36` status `ready` deltaP `-11.2634` edge `0.1219` maxDD `-1.2215`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

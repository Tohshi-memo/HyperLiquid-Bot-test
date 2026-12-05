# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T05:52:29.775059+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `6650`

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

- `market_context_high->unknown_4h` score `560.0375` n `91` status `ready` deltaP `2.5596` edge `46.6594` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `19.2074` n `91` status `ready` deltaP `30.4583` edge `2.7498` maxDD `-29.5625`
- `market_context_high->equity_24h` score `13.3939` n `91` status `ready` deltaP `22.8613` edge `0.9834` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `8.3134` n `91` status `ready` deltaP `29.8379` edge `1.0841` maxDD `-11.376`
- `market_context_high->commodity_24h` score `6.5727` n `91` status `ready` deltaP `41.5007` edge `0.3634` maxDD `-3.3879`
- `market_context_high->crypto_alt_24h` score `6.1741` n `91` status `ready` deltaP `25.3682` edge `1.692` maxDD `-74.5655`
- `market_context_high->index_24h` score `3.7543` n `91` status `ready` deltaP `27.0833` edge `0.1323` maxDD `0.0`
- `market_context_high->crypto_alt_4h` score `3.0123` n `91` status `ready` deltaP `14.9173` edge `0.7264` maxDD `-23.839`
- `market_context_high->fx_1h` score `0.5875` n `91` status `ready` deltaP `11.3855` edge `0.0014` maxDD `-0.2674`
- `market_context_high->equity_4h` score `0.463` n `91` status `ready` deltaP `7.1814` edge `0.1813` maxDD `-4.2518`
- `market_context_high->crypto_major_1h` score `0.4175` n `91` status `ready` deltaP `4.1899` edge `0.1785` maxDD `-9.5656`
- `market_context_high->commodity_4h` score `-0.1398` n `91` status `ready` deltaP `1.6349` edge `0.0537` maxDD `-1.0997`
- `market_context_high->crypto_alt_1h` score `-0.1743` n `91` status `ready` deltaP `-0.2057` edge `0.1366` maxDD `-8.9397`
- `market_context_high->commodity_1h` score `-0.2019` n `91` status `ready` deltaP `4.343` edge `0.0013` maxDD `-1.1581`
- `market_context_high->fx_4h` score `-0.2859` n `91` status `ready` deltaP `7.3205` edge `-0.0021` maxDD `-1.3089`
- `market_context_high->index_1h` score `-0.3784` n `91` status `ready` deltaP `-0.6958` edge `0.0014` maxDD `-0.2889`
- `market_context_high->fx_24h` score `-0.5515` n `91` status `ready` deltaP `14.3773` edge `0.0379` maxDD `-5.0429`
- `market_context_high->index_4h` score `-0.6851` n `91` status `ready` deltaP `-4.0806` edge `0.0272` maxDD `-0.3594`
- `market_context_high->equity_1h` score `-0.7668` n `91` status `ready` deltaP `-1.8424` edge `-0.001` maxDD `-3.1358`
- `market_context_high->metal_1h` score `-1.5814` n `91` status `ready` deltaP `-8.1398` edge `-0.015` maxDD `-1.0013`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

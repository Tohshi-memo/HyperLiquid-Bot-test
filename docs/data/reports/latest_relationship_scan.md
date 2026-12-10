# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T02:22:30.749730+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `104`

- Symbol pattern count: `9295`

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

- `news_risk_high->crypto_major_24h` score `84.1289` n `49` status `ready` deltaP `48.9123` edge `6.7963` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `72.0138` n `49` status `ready` deltaP `44.6181` edge `5.7037` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `22.5761` n `31` status `ready` deltaP `51.9817` edge `1.5348` maxDD `0.0`
- `news_risk_high->equity_24h` score `19.7983` n `49` status `ready` deltaP `46.1345` edge `1.3595` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.4108` n `49` status `ready` deltaP `31.5735` edge `1.0439` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `11.0903` n `49` status `ready` deltaP `29.8967` edge `0.8045` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `10.523` n `31` status `ready` deltaP `30.9501` edge `0.7213` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.3218` n `49` status `ready` deltaP `41.3513` edge `0.3834` maxDD `-0.5806`
- `news_risk_high->index_24h` score `6.2047` n `49` status `ready` deltaP `52.6006` edge `0.1806` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `6.014` n `49` status `ready` deltaP `52.1259` edge `0.1579` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `5.2435` n `31` status `ready` deltaP `17.9592` edge `0.3459` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.3336` n `49` status `ready` deltaP `45.9277` edge `0.0739` maxDD `-0.183`
- `news_risk_high->crypto_major_1h` score `2.6924` n `49` status `ready` deltaP `10.586` edge `0.2822` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.3335` n `49` status `ready` deltaP `29.7692` edge `0.0141` maxDD `-0.1146`
- `news_risk_high->crypto_alt_1h` score `1.6744` n `49` status `ready` deltaP `7.1031` edge `0.1885` maxDD `-6.039`
- `market_context_high->fx_4h` score `1.6524` n `31` status `ready` deltaP `21.4743` edge `0.0257` maxDD `-0.1598`
- `market_context_high->index_4h` score `1.6511` n `31` status `ready` deltaP `20.1809` edge `0.0213` maxDD `-0.1266`
- `market_context_high->equity_4h` score `1.4643` n `31` status `ready` deltaP `15.7356` edge `0.0695` maxDD `-1.8569`
- `news_risk_high->metal_4h` score `1.427` n `49` status `ready` deltaP `21.8517` edge `0.0082` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.3716` n `49` status `ready` deltaP `18.3154` edge `0.019` maxDD `-0.1441`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

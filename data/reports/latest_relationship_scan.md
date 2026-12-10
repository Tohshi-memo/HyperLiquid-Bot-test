# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T02:07:27.632548+00:00`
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

- `news_risk_high->crypto_major_24h` score `84.2868` n `49` status `ready` deltaP `49.0859` edge `6.8083` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `72.1021` n `49` status `ready` deltaP `44.7917` edge `5.7099` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `22.6229` n `31` status `ready` deltaP `51.9817` edge `1.5387` maxDD `0.0`
- `news_risk_high->equity_24h` score `19.7743` n `49` status `ready` deltaP `46.1345` edge `1.3575` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.4576` n `49` status `ready` deltaP `31.5735` edge `1.0478` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `11.1335` n `49` status `ready` deltaP `29.8967` edge `0.8081` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `10.5662` n `31` status `ready` deltaP `30.9501` edge `0.7249` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.3206` n `49` status `ready` deltaP `41.3513` edge `0.3833` maxDD `-0.5806`
- `news_risk_high->index_24h` score `6.2023` n `49` status `ready` deltaP `52.6006` edge `0.1804` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.9977` n `49` status `ready` deltaP `51.9523` edge `0.1577` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `5.2375` n `31` status `ready` deltaP `17.9592` edge `0.3454` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.3336` n `49` status `ready` deltaP `45.9277` edge `0.0739` maxDD `-0.183`
- `news_risk_high->crypto_major_1h` score `2.6864` n `49` status `ready` deltaP `10.586` edge `0.2817` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.3335` n `49` status `ready` deltaP `29.7692` edge `0.0141` maxDD `-0.1146`
- `news_risk_high->crypto_alt_1h` score `1.672` n `49` status `ready` deltaP `7.1031` edge `0.1883` maxDD `-6.039`
- `market_context_high->fx_4h` score `1.6524` n `31` status `ready` deltaP `21.4743` edge `0.0257` maxDD `-0.1598`
- `market_context_high->index_4h` score `1.6475` n `31` status `ready` deltaP `20.1809` edge `0.021` maxDD `-0.1266`
- `market_context_high->equity_4h` score `1.4343` n `31` status `ready` deltaP `15.7356` edge `0.067` maxDD `-1.8569`
- `news_risk_high->metal_4h` score `1.415` n `49` status `ready` deltaP `21.8517` edge `0.0072` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.386` n `49` status `ready` deltaP `18.4651` edge `0.0192` maxDD `-0.1441`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

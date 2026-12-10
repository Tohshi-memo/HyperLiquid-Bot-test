# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T18:22:32.717788+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10877`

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

- `market_context_high->unknown_24h` score `902.8122` n `31` status `ready` deltaP `3.2929` edge `75.2124` maxDD `0.0`
- `news_risk_high->unknown_24h` score `225.5226` n `49` status `ready` deltaP `3.2929` edge `18.7716` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `80.4994` n `49` status `ready` deltaP `45.0041` edge `6.5199` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `67.8991` n `49` status `ready` deltaP `38.6482` edge `5.4006` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `29.1975` n `31` status `ready` deltaP `35.4224` edge `2.204` maxDD `-0.2287`
- `market_context_high->equity_24h` score `28.9455` n `31` status `ready` deltaP `45.7539` edge `2.1071` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `21.9745` n `31` status `ready` deltaP `52.8158` edge `1.4791` maxDD `0.0`
- `market_context_high->crypto_major_24h` score `18.5153` n `31` status `ready` deltaP `15.6426` edge `1.6853` maxDD `-16.7312`
- `news_risk_high->equity_24h` score `15.7068` n `49` status `ready` deltaP `39.6315` edge `1.0619` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `13.8091` n `49` status `ready` deltaP `32.4076` edge `0.9882` maxDD `-3.2794`
- `news_risk_high->unknown_1h` score `12.8708` n `49` status `ready` deltaP `1.8666` edge `1.0755` maxDD `-0.5632`
- `news_risk_high->crypto_alt_4h` score `10.2873` n `49` status `ready` deltaP `28.7547` edge `0.7452` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `9.72` n `31` status `ready` deltaP `29.8081` edge `0.662` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `6.4008` n `49` status `ready` deltaP `37.5942` edge `0.3317` maxDD `-0.5806`
- `news_risk_high->metal_24h` score `5.2504` n `49` status `ready` deltaP `48.5658` edge `0.118` maxDD `-0.0059`
- `news_risk_high->index_24h` score `5.1948` n `49` status `ready` deltaP `44.523` edge `0.1503` maxDD `-0.1373`
- `market_context_high->unknown_4h` score `4.7887` n `31` status `ready` deltaP `2.7103` edge `0.3915` maxDD `-0.5073`
- `market_context_high->crypto_major_1h` score `4.7626` n `31` status `ready` deltaP `15.8634` edge `0.3198` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.0143` n `49` status `ready` deltaP `43.8574` edge `0.0611` maxDD `-0.183`
- `market_context_high->index_24h` score `3.2108` n `31` status `ready` deltaP `26.8798` edge `0.1271` maxDD `-0.432`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

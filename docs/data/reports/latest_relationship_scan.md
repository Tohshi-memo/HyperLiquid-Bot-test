# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T14:37:30.471913+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10655`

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

- `market_context_high->unknown_24h` score `861.4799` n `31` status `ready` deltaP `3.2986` edge `71.768` maxDD `0.0`
- `news_risk_high->unknown_24h` score `184.1903` n `49` status `ready` deltaP `3.2986` edge `15.3272` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `80.6654` n `49` status `ready` deltaP `44.9193` edge `6.5343` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `68.7749` n `49` status `ready` deltaP `38.5417` edge `5.4743` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `30.0734` n `31` status `ready` deltaP `35.3159` edge `2.2777` maxDD `-0.2287`
- `market_context_high->equity_24h` score `29.3539` n `31` status `ready` deltaP `45.8333` edge `2.1406` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `22.0557` n `31` status `ready` deltaP `52.2866` edge `1.4894` maxDD `0.0`
- `market_context_high->crypto_major_24h` score `18.6813` n `31` status `ready` deltaP `15.5578` edge `1.6997` maxDD `-16.7312`
- `news_risk_high->equity_24h` score `16.1152` n `49` status `ready` deltaP `39.7109` edge `1.0954` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `13.8904` n `49` status `ready` deltaP `31.8784` edge `0.9985` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `10.4847` n `49` status `ready` deltaP `28.3723` edge `0.7642` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `9.9174` n `31` status `ready` deltaP `29.4257` edge `0.681` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `6.8644` n `49` status `ready` deltaP `39.7888` edge `0.3557` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.2346` n `49` status `ready` deltaP `44.6145` edge `0.153` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.0073` n `49` status `ready` deltaP `47.612` edge `0.1041` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `4.759` n `31` status `ready` deltaP `16.0131` edge `0.3185` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.1606` n `49` status `ready` deltaP `44.8606` edge `0.0666` maxDD `-0.183`
- `news_risk_high->unknown_1h` score `4.1432` n `49` status `ready` deltaP `1.8666` edge `0.3482` maxDD `-0.5632`
- `market_context_high->unknown_4h` score `3.3103` n `31` status `ready` deltaP `2.1096` edge `0.2723` maxDD `-0.5073`
- `market_context_high->index_24h` score `3.2505` n `31` status `ready` deltaP `26.9713` edge `0.1298` maxDD `-0.432`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

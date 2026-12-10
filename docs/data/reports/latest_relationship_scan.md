# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T19:22:32.935254+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10909`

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

- `market_context_high->unknown_24h` score `903.6618` n `31` status `ready` deltaP `3.2929` edge `75.2832` maxDD `0.0`
- `news_risk_high->unknown_24h` score `226.3722` n `49` status `ready` deltaP `3.2929` edge `18.8424` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `80.3974` n `49` status `ready` deltaP `45.0041` edge `6.5114` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `67.6025` n `49` status `ready` deltaP `38.3016` edge `5.3782` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `28.901` n `31` status `ready` deltaP `35.0758` edge `2.1816` maxDD `-0.2287`
- `market_context_high->equity_24h` score `28.8999` n `31` status `ready` deltaP `45.7539` edge `2.1033` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `22.2956` n `31` status `ready` deltaP `53.4247` edge `1.5018` maxDD `0.0`
- `market_context_high->crypto_major_24h` score `18.4133` n `31` status `ready` deltaP `15.6426` edge `1.6768` maxDD `-16.7312`
- `news_risk_high->unknown_1h` score `15.8072` n `49` status `ready` deltaP `2.0163` edge `1.3192` maxDD `-0.5632`
- `news_risk_high->equity_24h` score `15.6612` n `49` status `ready` deltaP `39.6315` edge `1.0581` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.1302` n `49` status `ready` deltaP `33.0165` edge `1.0109` maxDD `-3.2794`
- `market_context_high->unknown_4h` score `13.2055` n `31` status `ready` deltaP `2.7103` edge `1.0929` maxDD `-0.5073`
- `news_risk_high->crypto_alt_4h` score `10.5328` n `49` status `ready` deltaP `29.3635` edge `0.7616` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `9.9655` n `31` status `ready` deltaP `30.4169` edge `0.6784` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `6.2518` n `49` status `ready` deltaP `36.9009` edge `0.3239` maxDD `-0.5806`
- `news_risk_high->metal_24h` score `5.34` n `49` status `ready` deltaP `49.0857` edge `0.122` maxDD `-0.0059`
- `news_risk_high->index_24h` score `5.1888` n `49` status `ready` deltaP `44.523` edge `0.1498` maxDD `-0.1373`
- `market_context_high->crypto_major_1h` score `4.7518` n `31` status `ready` deltaP `16.0131` edge `0.3179` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.0107` n `49` status `ready` deltaP `43.8574` edge `0.0608` maxDD `-0.183`
- `market_context_high->index_24h` score `3.2048` n `31` status `ready` deltaP `26.8798` edge `0.1266` maxDD `-0.432`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

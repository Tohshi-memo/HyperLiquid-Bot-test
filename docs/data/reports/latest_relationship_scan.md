# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T19:37:28.042806+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10929`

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

- `market_context_high->unknown_24h` score `902.7954` n `31` status `ready` deltaP `3.2929` edge `75.211` maxDD `0.0`
- `news_risk_high->unknown_24h` score `225.5058` n `49` status `ready` deltaP `3.2929` edge `18.7702` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `80.3458` n `49` status `ready` deltaP `45.0041` edge `6.5071` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `67.4927` n `49` status `ready` deltaP `38.1282` edge `5.3702` maxDD `0.0`
- `market_context_high->equity_24h` score `28.8843` n `31` status `ready` deltaP `45.7539` edge `2.102` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `28.7911` n `31` status `ready` deltaP `34.9024` edge `2.1736` maxDD `-0.2287`
- `market_context_high->crypto_major_4h` score `22.351` n `31` status `ready` deltaP `53.5769` edge `1.5054` maxDD `0.0`
- `market_context_high->crypto_major_24h` score `18.3617` n `31` status `ready` deltaP `15.6426` edge `1.6725` maxDD `-16.7312`
- `news_risk_high->unknown_1h` score `16.3616` n `49` status `ready` deltaP `2.166` edge `1.3644` maxDD `-0.5632`
- `news_risk_high->equity_24h` score `15.6456` n `49` status `ready` deltaP `39.6315` edge `1.0568` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.1856` n `49` status `ready` deltaP `33.1687` edge `1.0145` maxDD `-3.2794`
- `market_context_high->unknown_4h` score `13.7565` n `31` status `ready` deltaP `2.8625` edge `1.1378` maxDD `-0.5073`
- `news_risk_high->crypto_alt_4h` score `10.5738` n `49` status `ready` deltaP `29.5157` edge `0.764` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `10.0065` n `31` status `ready` deltaP `30.5691` edge `0.6808` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `6.2175` n `49` status `ready` deltaP `36.7276` edge `0.3222` maxDD `-0.5806`
- `news_risk_high->metal_24h` score `5.3646` n `49` status `ready` deltaP `49.259` edge `0.1229` maxDD `-0.0059`
- `news_risk_high->index_24h` score `5.1864` n `49` status `ready` deltaP `44.523` edge `0.1496` maxDD `-0.1373`
- `market_context_high->crypto_major_1h` score `4.7182` n `31` status `ready` deltaP `15.8634` edge `0.3161` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.0119` n `49` status `ready` deltaP `43.8574` edge `0.0609` maxDD `-0.183`
- `market_context_high->index_24h` score `3.2024` n `31` status `ready` deltaP `26.8798` edge `0.1264` maxDD `-0.432`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

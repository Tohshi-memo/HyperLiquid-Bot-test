# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T19:52:35.199724+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10933`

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

- `market_context_high->unknown_24h` score `901.8486` n `31` status `ready` deltaP `3.2929` edge `75.1321` maxDD `0.0`
- `news_risk_high->unknown_24h` score `224.559` n `49` status `ready` deltaP `3.2929` edge `18.6913` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `80.3122` n `49` status `ready` deltaP `45.0041` edge `6.5043` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `67.4104` n `49` status `ready` deltaP `37.9549` edge `5.3645` maxDD `0.0`
- `market_context_high->equity_24h` score `28.8747` n `31` status `ready` deltaP `45.7539` edge `2.1012` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `28.7088` n `31` status `ready` deltaP `34.7291` edge `2.1679` maxDD `-0.2287`
- `market_context_high->crypto_major_4h` score `22.3954` n `31` status `ready` deltaP `53.5769` edge `1.5091` maxDD `0.0`
- `market_context_high->crypto_major_24h` score `18.3281` n `31` status `ready` deltaP `15.6426` edge `1.6697` maxDD `-16.7312`
- `news_risk_high->unknown_1h` score `16.7912` n `49` status `ready` deltaP `2.166` edge `1.4002` maxDD `-0.5632`
- `news_risk_high->equity_24h` score `15.636` n `49` status `ready` deltaP `39.6315` edge `1.056` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.23` n `49` status `ready` deltaP `33.1687` edge `1.0182` maxDD `-3.2794`
- `market_context_high->unknown_4h` score `14.1897` n `31` status `ready` deltaP `2.8625` edge `1.1739` maxDD `-0.5073`
- `news_risk_high->crypto_alt_4h` score `10.6208` n `49` status `ready` deltaP `29.6679` edge `0.7669` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `10.0534` n `31` status `ready` deltaP `30.7213` edge `0.6837` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `6.1845` n `49` status `ready` deltaP `36.5543` edge `0.3206` maxDD `-0.5806`
- `news_risk_high->metal_24h` score `5.3953` n `49` status `ready` deltaP `49.4323` edge `0.1243` maxDD `-0.0059`
- `news_risk_high->index_24h` score `5.1852` n `49` status `ready` deltaP `44.523` edge `0.1495` maxDD `-0.1373`
- `market_context_high->crypto_major_1h` score `4.7266` n `31` status `ready` deltaP `15.8634` edge `0.3168` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `3.9974` n `49` status `ready` deltaP `43.7052` edge `0.0607` maxDD `-0.183`
- `market_context_high->index_24h` score `3.2012` n `31` status `ready` deltaP `26.8798` edge `0.1263` maxDD `-0.432`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T20:22:31.883247+00:00`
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

- `market_context_high->unknown_24h` score `895.9974` n `31` status `ready` deltaP `3.2929` edge `74.6445` maxDD `0.0`
- `news_risk_high->unknown_24h` score `218.7078` n `49` status `ready` deltaP `3.2929` edge `18.2037` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `80.2738` n `49` status `ready` deltaP `45.0041` edge `6.5011` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `67.2765` n `49` status `ready` deltaP `37.7816` edge `5.3545` maxDD `0.0`
- `market_context_high->equity_24h` score `28.8627` n `31` status `ready` deltaP `45.7539` edge `2.1002` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `28.575` n `31` status `ready` deltaP `34.5558` edge `2.1579` maxDD `-0.2287`
- `market_context_high->crypto_major_4h` score `22.5155` n `31` status `ready` deltaP `53.7291` edge `1.5181` maxDD `0.0`
- `market_context_high->crypto_major_24h` score `18.2897` n `31` status `ready` deltaP `15.6426` edge `1.6665` maxDD `-16.7312`
- `news_risk_high->equity_24h` score `15.624` n `49` status `ready` deltaP `39.6315` edge `1.055` maxDD `-0.7099`
- `news_risk_high->unknown_1h` score `15.3716` n `49` status `ready` deltaP `2.166` edge `1.2819` maxDD `-0.5632`
- `market_context_high->unknown_4h` score `15.1449` n `31` status `ready` deltaP `2.8625` edge `1.2535` maxDD `-0.5073`
- `news_risk_high->crypto_major_4h` score `14.3502` n `49` status `ready` deltaP `33.3209` edge `1.0272` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `10.7291` n `49` status `ready` deltaP `29.9723` edge `0.7739` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `10.1618` n `31` status `ready` deltaP `31.0257` edge `0.6907` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `6.1159` n `49` status `ready` deltaP `36.2077` edge `0.3172` maxDD `-0.5806`
- `news_risk_high->metal_24h` score `5.4602` n `49` status `ready` deltaP `49.779` edge `0.1274` maxDD `-0.0059`
- `news_risk_high->index_24h` score `5.184` n `49` status `ready` deltaP `44.523` edge `0.1494` maxDD `-0.1373`
- `market_context_high->crypto_major_1h` score `4.7794` n `31` status `ready` deltaP `15.8634` edge `0.3212` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `3.9962` n `49` status `ready` deltaP `43.7052` edge `0.0606` maxDD `-0.183`
- `market_context_high->index_24h` score `3.2` n `31` status `ready` deltaP `26.8798` edge `0.1262` maxDD `-0.432`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

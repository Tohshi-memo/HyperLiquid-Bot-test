# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-11T03:52:26.422214+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10936`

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

- `market_context_high->unknown_24h` score `555.3366` n `31` status `ready` deltaP `3.2929` edge `46.2561` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `75.4954` n `49` status `ready` deltaP `45.0041` edge `6.1029` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `61.6983` n `49` status `ready` deltaP `37.6083` edge `4.8908` maxDD `0.0`
- `market_context_high->equity_24h` score `28.7775` n `31` status `ready` deltaP `45.7539` edge `2.0931` maxDD `0.0`
- `news_risk_high->unknown_1h` score `28.7276` n `49` status `ready` deltaP `2.166` edge `2.3949` maxDD `-0.5632`
- `market_context_high->crypto_alt_24h` score `22.9967` n `31` status `ready` deltaP `34.3825` edge `1.6942` maxDD `-0.2287`
- `market_context_high->crypto_major_4h` score `22.4521` n `31` status `ready` deltaP `54.4207` edge `1.5082` maxDD `0.0`
- `market_context_high->unknown_4h` score `18.3616` n `31` status `ready` deltaP `2.8718` edge `1.5215` maxDD `-0.5073`
- `news_risk_high->equity_24h` score `15.5388` n `49` status `ready` deltaP `39.6315` edge `1.0479` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.2867` n `49` status `ready` deltaP `34.0125` edge `1.0173` maxDD `-3.2794`
- `market_context_high->crypto_major_24h` score `13.5113` n `31` status `ready` deltaP `15.6426` edge `1.2683` maxDD `-16.7312`
- `news_risk_high->crypto_alt_4h` score `10.7602` n `49` status `ready` deltaP `30.8113` edge `0.7709` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `10.1929` n `31` status `ready` deltaP `31.8647` edge `0.6877` maxDD `-2.0577`
- `news_risk_high->metal_24h` score `6.8175` n `49` status `ready` deltaP `54.805` edge `0.207` maxDD `-0.0059`
- `news_risk_high->commodity_24h` score `5.3801` n `49` status `ready` deltaP `33.9547` edge `0.2709` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.1768` n `49` status `ready` deltaP `44.523` edge `0.1488` maxDD `-0.1373`
- `market_context_high->crypto_major_1h` score `5.0516` n `31` status `ready` deltaP `17.3604` edge `0.3339` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.1012` n `49` status `ready` deltaP `44.4033` edge `0.0647` maxDD `-0.183`
- `market_context_high->index_24h` score `3.1928` n `31` status `ready` deltaP `26.8798` edge `0.1256` maxDD `-0.432`
- `market_context_high->equity_4h` score `2.8646` n `31` status `ready` deltaP `19.3941` edge `0.1618` maxDD `-1.8569`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

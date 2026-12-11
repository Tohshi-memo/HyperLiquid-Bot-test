# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-11T02:52:38.177170+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10912`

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

- `market_context_high->unknown_24h` score `603.4002` n `31` status `ready` deltaP `3.2929` edge `50.2614` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `76.3354` n `49` status `ready` deltaP `45.0041` edge `6.1729` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `62.5599` n `49` status `ready` deltaP `37.6083` edge `4.9626` maxDD `0.0`
- `market_context_high->equity_24h` score `28.6863` n `31` status `ready` deltaP `45.7539` edge `2.0855` maxDD `0.0`
- `news_risk_high->unknown_1h` score `25.8764` n `49` status `ready` deltaP `2.166` edge `2.1573` maxDD `-0.5632`
- `market_context_high->crypto_alt_24h` score `23.8583` n `31` status `ready` deltaP `34.3825` edge `1.766` maxDD `-0.2287`
- `market_context_high->crypto_major_4h` score `22.4953` n `31` status `ready` deltaP `54.4207` edge `1.5118` maxDD `0.0`
- `market_context_high->unknown_4h` score `18.3508` n `31` status `ready` deltaP `2.8718` edge `1.5206` maxDD `-0.5073`
- `news_risk_high->equity_24h` score `15.4476` n `49` status `ready` deltaP `39.6315` edge `1.0403` maxDD `-0.7099`
- `market_context_high->crypto_major_24h` score `14.3513` n `31` status `ready` deltaP `15.6426` edge `1.3383` maxDD `-16.7312`
- `news_risk_high->crypto_major_4h` score `14.3299` n `49` status `ready` deltaP `34.0125` edge `1.0209` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `10.7516` n `49` status `ready` deltaP `30.6589` edge `0.7712` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `10.1843` n `31` status `ready` deltaP `31.7123` edge `0.688` maxDD `-2.0577`
- `news_risk_high->metal_24h` score `6.6013` n `49` status `ready` deltaP `54.1117` edge `0.1936` maxDD `-0.0059`
- `news_risk_high->commodity_24h` score `5.4425` n `49` status `ready` deltaP `33.9547` edge `0.2761` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.1612` n `49` status `ready` deltaP `44.523` edge `0.1475` maxDD `-0.1373`
- `market_context_high->crypto_major_1h` score `5.0252` n `31` status `ready` deltaP `17.061` edge `0.3337` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.0844` n `49` status `ready` deltaP `44.4033` edge `0.0633` maxDD `-0.183`
- `market_context_high->index_24h` score `3.1772` n `31` status `ready` deltaP `26.8798` edge `0.1243` maxDD `-0.432`
- `market_context_high->equity_4h` score `2.9474` n `31` status `ready` deltaP `19.3941` edge `0.1687` maxDD `-1.8569`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

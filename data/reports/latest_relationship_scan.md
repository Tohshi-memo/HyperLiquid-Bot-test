# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T23:37:32.609132+00:00`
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

- `market_context_high->unknown_24h` score `756.4938` n `31` status `ready` deltaP `3.2929` edge `63.0192` maxDD `0.0`
- `news_risk_high->unknown_24h` score `79.2042` n `49` status `ready` deltaP `3.2929` edge `6.5784` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `79.0894` n `49` status `ready` deltaP `45.0041` edge `6.4024` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `65.7519` n `49` status `ready` deltaP `37.6083` edge `5.2286` maxDD `0.0`
- `market_context_high->unknown_4h` score `30.4108` n `31` status `ready` deltaP `2.8718` edge `2.5256` maxDD `-0.5073`
- `market_context_high->equity_24h` score `28.9251` n `31` status `ready` deltaP `45.7539` edge `2.1054` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `27.0503` n `31` status `ready` deltaP `34.3825` edge `2.032` maxDD `-0.2287`
- `market_context_high->crypto_major_4h` score `22.7413` n `31` status `ready` deltaP `54.4207` edge `1.5323` maxDD `0.0`
- `market_context_high->crypto_major_24h` score `17.1053` n `31` status `ready` deltaP `15.6426` edge `1.5678` maxDD `-16.7312`
- `news_risk_high->equity_24h` score `15.6864` n `49` status `ready` deltaP `39.6315` edge `1.0602` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.5759` n `49` status `ready` deltaP `34.0125` edge `1.0414` maxDD `-3.2794`
- `news_risk_high->unknown_1h` score `13.1696` n `49` status `ready` deltaP `2.166` edge `1.0984` maxDD `-0.5632`
- `news_risk_high->crypto_alt_4h` score `10.8824` n `49` status `ready` deltaP `30.6589` edge `0.7821` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `10.3151` n `31` status `ready` deltaP `31.7123` edge `0.6989` maxDD `-2.0577`
- `news_risk_high->metal_24h` score `6.0605` n `49` status `ready` deltaP `52.032` edge `0.1624` maxDD `-0.0059`
- `news_risk_high->commodity_24h` score `5.7301` n `49` status `ready` deltaP `34.4746` edge `0.2966` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.19` n `49` status `ready` deltaP `44.523` edge `0.1499` maxDD `-0.1373`
- `market_context_high->crypto_major_1h` score `5.0745` n `31` status `ready` deltaP `16.9113` edge `0.3388` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.0712` n `49` status `ready` deltaP `44.4033` edge `0.0622` maxDD `-0.183`
- `market_context_high->equity_4h` score `3.4478` n `31` status `ready` deltaP `19.3941` edge `0.2104` maxDD `-1.8569`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

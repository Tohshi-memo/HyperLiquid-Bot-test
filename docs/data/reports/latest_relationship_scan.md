# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T17:22:42.009167+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10827`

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

- `market_context_high->unknown_24h` score `890.169` n `31` status `ready` deltaP `3.2929` edge `74.1588` maxDD `0.0`
- `news_risk_high->unknown_24h` score `212.8794` n `49` status `ready` deltaP `3.2929` edge `17.718` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `80.6422` n `49` status `ready` deltaP `45.0041` edge `6.5318` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `68.1967` n `49` status `ready` deltaP `38.6482` edge `5.4254` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `29.4951` n `31` status `ready` deltaP `35.4224` edge `2.2288` maxDD `-0.2287`
- `market_context_high->equity_24h` score `29.0607` n `31` status `ready` deltaP `45.7539` edge `2.1167` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `21.8407` n `31` status `ready` deltaP `52.3592` edge `1.471` maxDD `0.0`
- `market_context_high->crypto_major_24h` score `18.6581` n `31` status `ready` deltaP `15.6426` edge `1.6972` maxDD `-16.7312`
- `news_risk_high->equity_24h` score `15.822` n `49` status `ready` deltaP `39.6315` edge `1.0715` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `13.6754` n `49` status `ready` deltaP `31.951` edge `0.9801` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `10.1716` n `49` status `ready` deltaP `28.298` edge `0.7386` maxDD `-3.0365`
- `market_context_high->unknown_4h` score `10.0375` n `31` status `ready` deltaP `2.7103` edge `0.8289` maxDD `-0.5073`
- `market_context_high->crypto_alt_4h` score `9.6043` n `31` status `ready` deltaP `29.3514` edge `0.6554` maxDD `-2.0577`
- `news_risk_high->unknown_1h` score `6.6512` n `49` status `ready` deltaP `1.8516` edge `0.5573` maxDD `-0.5632`
- `news_risk_high->commodity_24h` score `6.5463` n `49` status `ready` deltaP `38.2874` edge `0.3392` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.2032` n `49` status `ready` deltaP `44.523` edge `0.151` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.1337` n `49` status `ready` deltaP `47.8725` edge `0.1129` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `4.8836` n `31` status `ready` deltaP `16.0856` edge `0.3284` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.0605` n `49` status `ready` deltaP `44.314` edge `0.0619` maxDD `-0.183`
- `market_context_high->index_24h` score `3.2192` n `31` status `ready` deltaP `26.8798` edge `0.1278` maxDD `-0.432`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

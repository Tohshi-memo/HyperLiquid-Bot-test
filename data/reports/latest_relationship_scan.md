# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-11T00:22:30.403364+00:00`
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

- `market_context_high->unknown_24h` score `721.4586` n `31` status `ready` deltaP `3.2929` edge `60.0996` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `78.5746` n `49` status `ready` deltaP `45.0041` edge `6.3595` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `65.0787` n `49` status `ready` deltaP `37.6083` edge `5.1725` maxDD `0.0`
- `news_risk_high->unknown_24h` score `44.169` n `49` status `ready` deltaP `3.2929` edge `3.6588` maxDD `0.0`
- `market_context_high->equity_24h` score `28.9563` n `31` status `ready` deltaP `45.7539` edge `2.108` maxDD `0.0`
- `market_context_high->unknown_4h` score `26.9452` n `31` status `ready` deltaP `2.8718` edge `2.2368` maxDD `-0.5073`
- `market_context_high->crypto_alt_24h` score `26.3771` n `31` status `ready` deltaP `34.3825` edge `1.9759` maxDD `-0.2287`
- `market_context_high->crypto_major_4h` score `22.7809` n `31` status `ready` deltaP `54.4207` edge `1.5356` maxDD `0.0`
- `market_context_high->crypto_major_24h` score `16.5905` n `31` status `ready` deltaP `15.6426` edge `1.5249` maxDD `-16.7312`
- `news_risk_high->equity_24h` score `15.7176` n `49` status `ready` deltaP `39.6315` edge `1.0628` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.6155` n `49` status `ready` deltaP `34.0125` edge `1.0447` maxDD `-3.2794`
- `news_risk_high->unknown_1h` score `11.69` n `49` status `ready` deltaP `2.0163` edge `0.9761` maxDD `-0.5632`
- `news_risk_high->crypto_alt_4h` score `10.898` n `49` status `ready` deltaP `30.6589` edge `0.7834` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `10.3307` n `31` status `ready` deltaP `31.7123` edge `0.7002` maxDD `-2.0577`
- `news_risk_high->metal_24h` score `6.2041` n `49` status `ready` deltaP `52.5519` edge `0.1709` maxDD `-0.0059`
- `news_risk_high->commodity_24h` score `5.6797` n `49` status `ready` deltaP `34.4746` edge `0.2924` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.1912` n `49` status `ready` deltaP `44.523` edge `0.15` maxDD `-0.1373`
- `market_context_high->crypto_major_1h` score `5.1368` n `31` status `ready` deltaP `17.3604` edge `0.341` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.0784` n `49` status `ready` deltaP `44.4033` edge `0.0628` maxDD `-0.183`
- `market_context_high->equity_4h` score `3.401` n `31` status `ready` deltaP `19.3941` edge `0.2065` maxDD `-1.8569`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

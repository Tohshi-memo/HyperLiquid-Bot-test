# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T17:37:41.871843+00:00`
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

- `market_context_high->unknown_24h` score `891.8334` n `31` status `ready` deltaP `3.2929` edge `74.2975` maxDD `0.0`
- `news_risk_high->unknown_24h` score `214.5438` n `49` status `ready` deltaP `3.2929` edge `17.8567` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `80.6014` n `49` status `ready` deltaP `45.0041` edge `6.5284` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `68.1259` n `49` status `ready` deltaP `38.6482` edge `5.4195` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `29.4243` n `31` status `ready` deltaP `35.4224` edge `2.2229` maxDD `-0.2287`
- `market_context_high->equity_24h` score `29.0235` n `31` status `ready` deltaP `45.7539` edge `2.1136` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `21.8359` n `31` status `ready` deltaP `52.3592` edge `1.4706` maxDD `0.0`
- `market_context_high->crypto_major_24h` score `18.6173` n `31` status `ready` deltaP `15.6426` edge `1.6938` maxDD `-16.7312`
- `news_risk_high->equity_24h` score `15.7848` n `49` status `ready` deltaP `39.6315` edge `1.0684` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `13.6706` n `49` status `ready` deltaP `31.951` edge `0.9797` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `10.1728` n `49` status `ready` deltaP `28.298` edge `0.7387` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `9.6055` n `31` status `ready` deltaP `29.3514` edge `0.6555` maxDD `-2.0577`
- `news_risk_high->unknown_1h` score `6.6297` n `49` status `ready` deltaP `1.7022` edge `0.5565` maxDD `-0.5632`
- `news_risk_high->commodity_24h` score `6.506` n `49` status `ready` deltaP `38.1141` edge `0.337` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.2008` n `49` status `ready` deltaP `44.523` edge `0.1508` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.1632` n `49` status `ready` deltaP `48.0459` edge `0.1142` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `4.8704` n `31` status `ready` deltaP `16.0856` edge `0.3273` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.0423` n `49` status `ready` deltaP `44.1618` edge `0.0614` maxDD `-0.183`
- `market_context_high->index_24h` score `3.2168` n `31` status `ready` deltaP `26.8798` edge `0.1276` maxDD `-0.432`
- `market_context_high->unknown_4h` score `3.1651` n `31` status `ready` deltaP `2.7103` edge `0.2562` maxDD `-0.5073`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

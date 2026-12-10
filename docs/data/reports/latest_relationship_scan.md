# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T18:07:30.934432+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10829`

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

- `market_context_high->unknown_24h` score `895.185` n `31` status `ready` deltaP `3.2929` edge `74.5768` maxDD `0.0`
- `news_risk_high->unknown_24h` score `217.8954` n `49` status `ready` deltaP `3.2929` edge `18.136` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `80.539` n `49` status `ready` deltaP `45.0041` edge `6.5232` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `67.9759` n `49` status `ready` deltaP `38.6482` edge `5.407` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `29.2743` n `31` status `ready` deltaP `35.4224` edge `2.2104` maxDD `-0.2287`
- `market_context_high->equity_24h` score `28.9695` n `31` status `ready` deltaP `45.7539` edge `2.1091` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `21.9275` n `31` status `ready` deltaP `52.6636` edge `1.4762` maxDD `0.0`
- `market_context_high->crypto_major_24h` score `18.5549` n `31` status `ready` deltaP `15.6426` edge `1.6886` maxDD `-16.7312`
- `news_risk_high->equity_24h` score `15.7308` n `49` status `ready` deltaP `39.6315` edge `1.0639` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `13.7621` n `49` status `ready` deltaP `32.2554` edge `0.9853` maxDD `-3.2794`
- `news_risk_high->unknown_1h` score `10.5872` n `49` status `ready` deltaP `1.8666` edge `0.8852` maxDD `-0.5632`
- `news_risk_high->crypto_alt_4h` score `10.2547` n `49` status `ready` deltaP `28.6025` edge `0.7435` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `9.6874` n `31` status `ready` deltaP `29.6559` edge `0.6603` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `6.4351` n `49` status `ready` deltaP `37.7675` edge `0.3334` maxDD `-0.5806`
- `news_risk_high->metal_24h` score `5.2233` n `49` status `ready` deltaP `48.3925` edge `0.1169` maxDD `-0.0059`
- `news_risk_high->index_24h` score `5.1972` n `49` status `ready` deltaP `44.523` edge `0.1505` maxDD `-0.1373`
- `market_context_high->crypto_major_1h` score `4.801` n `31` status `ready` deltaP `16.0131` edge `0.322` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.0131` n `49` status `ready` deltaP `43.8574` edge `0.061` maxDD `-0.183`
- `market_context_high->index_24h` score `3.2132` n `31` status `ready` deltaP `26.8798` edge `0.1273` maxDD `-0.432`
- `market_context_high->equity_4h` score `2.5623` n `31` status `ready` deltaP `16.8753` edge `0.1534` maxDD `-1.8569`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

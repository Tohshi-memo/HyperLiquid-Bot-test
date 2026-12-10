# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T15:37:27.340796+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10733`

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

- `market_context_high->unknown_24h` score `875.8583` n `31` status `ready` deltaP `3.2986` edge `72.9662` maxDD `0.0`
- `news_risk_high->unknown_24h` score `198.5687` n `49` status `ready` deltaP `3.2986` edge `16.5254` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `80.7614` n `49` status `ready` deltaP `44.9193` edge `6.5423` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `68.6177` n `49` status `ready` deltaP `38.5417` edge `5.4612` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `29.9162` n `31` status `ready` deltaP `35.3159` edge `2.2646` maxDD `-0.2287`
- `market_context_high->equity_24h` score `29.208` n `31` status `ready` deltaP `45.6597` edge `2.1296` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `22.0077` n `31` status `ready` deltaP `52.2866` edge `1.4854` maxDD `0.0`
- `market_context_high->crypto_major_24h` score `18.7773` n `31` status `ready` deltaP `15.5578` edge `1.7077` maxDD `-16.7312`
- `news_risk_high->equity_24h` score `15.9693` n `49` status `ready` deltaP `39.5373` edge `1.0844` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `13.8424` n `49` status `ready` deltaP `31.8784` edge `0.9945` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `10.3561` n `49` status `ready` deltaP `28.2198` edge `0.7545` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `9.7888` n `31` status `ready` deltaP `29.2732` edge `0.6713` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `6.7742` n `49` status `ready` deltaP `39.4416` edge `0.3505` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.2075` n `49` status `ready` deltaP `44.4409` edge `0.1519` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.0301` n `49` status `ready` deltaP `47.612` edge `0.106` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `4.9593` n `31` status `ready` deltaP `16.4622` edge `0.3322` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.1306` n `49` status `ready` deltaP `44.8606` edge `0.0641` maxDD `-0.183`
- `market_context_high->unknown_4h` score `3.7331` n `31` status `ready` deltaP `2.4144` edge `0.3055` maxDD `-0.5073`
- `market_context_high->index_24h` score `3.2234` n `31` status `ready` deltaP `26.7977` edge `0.1287` maxDD `-0.432`
- `news_risk_high->fx_4h` score `2.4333` n `49` status `ready` deltaP `30.8363` edge `0.0153` maxDD `-0.1146`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T11:37:32.534433+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10381`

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

- `market_context_high->unknown_24h` score `834.5723` n `31` status `ready` deltaP `3.2986` edge `69.5257` maxDD `0.0`
- `news_risk_high->unknown_24h` score `157.2827` n `49` status `ready` deltaP `3.2986` edge `13.0849` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `80.0193` n `49` status `ready` deltaP `43.8776` edge `6.4874` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `68.8917` n `49` status `ready` deltaP `39.2361` edge `5.4794` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `30.1901` n `31` status `ready` deltaP `36.0103` edge `2.2828` maxDD `-0.2287`
- `market_context_high->equity_24h` score `29.7423` n `31` status `ready` deltaP `46.3542` edge `2.1695` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `21.2921` n `31` status `ready` deltaP `51.9817` edge `1.4278` maxDD `0.0`
- `market_context_high->crypto_major_24h` score `18.0352` n `31` status `ready` deltaP `14.5161` edge `1.6528` maxDD `-16.7312`
- `news_risk_high->unknown_1h` score `18.0345` n `49` status `ready` deltaP `1.5672` edge `1.5078` maxDD `-0.5632`
- `news_risk_high->equity_24h` score `16.5037` n `49` status `ready` deltaP `40.2318` edge `1.1243` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `13.1268` n `49` status `ready` deltaP `31.5735` edge `0.9369` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `9.8939` n `49` status `ready` deltaP `28.0674` edge `0.717` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `9.3266` n `31` status `ready` deltaP `29.1208` edge `0.6338` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.1718` n `49` status `ready` deltaP `41.3513` edge `0.3709` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.4119` n `49` status `ready` deltaP `46.3506` edge `0.1562` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.2291` n `49` status `ready` deltaP `48.48` edge `0.1168` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `4.5622` n `31` status `ready` deltaP `15.8634` edge `0.3031` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.2402` n `49` status `ready` deltaP `45.1655` edge `0.0712` maxDD `-0.183`
- `market_context_high->index_24h` score `3.4278` n `31` status `ready` deltaP `28.7074` edge `0.133` maxDD `-0.432`
- `news_risk_high->fx_4h` score `2.3493` n `49` status `ready` deltaP `29.9216` edge `0.0144` maxDD `-0.1146`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

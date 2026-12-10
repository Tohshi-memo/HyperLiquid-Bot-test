# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T11:52:29.608434+00:00`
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

- `market_context_high->unknown_24h` score `836.1959` n `31` status `ready` deltaP `3.2986` edge `69.661` maxDD `0.0`
- `news_risk_high->unknown_24h` score `158.9063` n `49` status `ready` deltaP `3.2986` edge `13.2202` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `80.0277` n `49` status `ready` deltaP `43.8776` edge `6.4881` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `68.8785` n `49` status `ready` deltaP `39.2361` edge `5.4783` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `30.1769` n `31` status `ready` deltaP `36.0103` edge `2.2817` maxDD `-0.2287`
- `market_context_high->equity_24h` score `29.6931` n `31` status `ready` deltaP `46.3542` edge `2.1654` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `21.3883` n `31` status `ready` deltaP `52.1341` edge `1.4348` maxDD `0.0`
- `news_risk_high->unknown_1h` score `18.3753` n `49` status `ready` deltaP `1.5672` edge `1.5362` maxDD `-0.5632`
- `market_context_high->crypto_major_24h` score `18.0436` n `31` status `ready` deltaP `14.5161` edge `1.6535` maxDD `-16.7312`
- `news_risk_high->equity_24h` score `16.4545` n `49` status `ready` deltaP `40.2318` edge `1.1202` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `13.223` n `49` status `ready` deltaP `31.7259` edge `0.9439` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `10.0045` n `49` status `ready` deltaP `28.2198` edge `0.7252` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `9.4372` n `31` status `ready` deltaP `29.2732` edge `0.642` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.1634` n `49` status `ready` deltaP `41.3513` edge `0.3702` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.3944` n `49` status `ready` deltaP `46.177` edge `0.1559` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.2159` n `49` status `ready` deltaP `48.48` edge `0.1157` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `4.5179` n `31` status `ready` deltaP `15.7137` edge `0.3004` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.2232` n `49` status `ready` deltaP `45.0131` edge `0.0708` maxDD `-0.183`
- `market_context_high->index_24h` score `3.4103` n `31` status `ready` deltaP `28.5338` edge `0.1327` maxDD `-0.432`
- `news_risk_high->fx_4h` score `2.3493` n `49` status `ready` deltaP `29.9216` edge `0.0144` maxDD `-0.1146`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

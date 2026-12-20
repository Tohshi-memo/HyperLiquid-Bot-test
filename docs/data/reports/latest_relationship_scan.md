# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T10:37:35.209671+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `8400`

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

- `news_risk_high->unknown_4h` score `950.1266` n `34` status `ready` deltaP `12.4103` edge `79.1017` maxDD `-0.2439`
- `news_risk_high->unknown_1h` score `45.1544` n `34` status `ready` deltaP `3.9098` edge `3.7539` maxDD `-0.7014`
- `news_risk_high->crypto_major_4h` score `2.3199` n `34` status `ready` deltaP `23.4218` edge `0.0562` maxDD `-0.5216`
- `news_risk_high->commodity_4h` score `1.7211` n `34` status `ready` deltaP `27.4301` edge `-0.0063` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `1.1774` n `34` status `ready` deltaP `17.3477` edge `0.004` maxDD `-0.056`
- `news_risk_high->fx_4h` score `0.8086` n `34` status `ready` deltaP `20.0233` edge `0.0048` maxDD `-0.1029`
- `news_risk_high->fx_1h` score `-0.085` n `34` status `ready` deltaP `2.7915` edge `0.0008` maxDD `-0.0917`
- `market_context_high->commodity_1h` score `-0.26` n `99` status `ready` deltaP `2.4875` edge `0.0077` maxDD `-0.3427`
- `news_risk_high->crypto_major_1h` score `-0.3053` n `34` status `ready` deltaP `5.2836` edge `-0.0244` maxDD `-1.6642`
- `news_risk_high->metal_4h` score `-0.3875` n `34` status `ready` deltaP `-0.4573` edge `0.0091` maxDD `-0.0677`
- `market_context_high->commodity_4h` score `-0.4834` n `87` status `ready` deltaP `3.1907` edge `0.0177` maxDD `-0.4094`
- `news_risk_high->equity_1h` score `-0.5674` n `34` status `ready` deltaP `2.4393` edge `-0.0504` maxDD `-0.7554`
- `market_context_high->fx_1h` score `-0.6102` n `99` status `ready` deltaP `-0.6548` edge `-0.0038` maxDD `-0.415`
- `news_risk_high->index_1h` score `-0.79` n `34` status `ready` deltaP `-10.4702` edge `-0.0051` maxDD `-0.11`
- `market_context_high->metal_1h` score `-1.01` n `99` status `ready` deltaP `-0.8045` edge `-0.0035` maxDD `-0.6911`
- `news_risk_high->index_4h` score `-1.114` n `34` status `ready` deltaP `-14.661` edge `-0.0142` maxDD `-0.1374`
- `market_context_high->index_4h` score `-1.1799` n `87` status `ready` deltaP `-6.9193` edge `-0.0032` maxDD `-0.4881`
- `news_risk_high->commodity_1h` score `-1.4306` n `34` status `ready` deltaP `-18.695` edge `-0.006` maxDD `-0.222`
- `market_context_high->index_1h` score `-1.5823` n `99` status `ready` deltaP `-11.2427` edge `-0.0064` maxDD `-0.3738`
- `news_risk_high->equity_4h` score `-1.6222` n `34` status `ready` deltaP `1.6141` edge `-0.1576` maxDD `-0.8906`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

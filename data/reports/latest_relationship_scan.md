# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T23:37:27.797198+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8408`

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

- `market_context_high->unknown_4h` score `23.9891` n `101` status `ready` deltaP `1.3735` edge `1.9966` maxDD `-0.2001`
- `market_context_high->commodity_24h` score `2.4076` n `83` status `ready` deltaP `28.1563` edge `0.0366` maxDD `-0.894`
- `market_context_high->equity_24h` score `2.3461` n `83` status `ready` deltaP `12.6255` edge `0.131` maxDD `-0.2397`
- `market_context_high->index_24h` score `0.5965` n `83` status `ready` deltaP `10.0214` edge `0.0356` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.2799` n `113` status `ready` deltaP `9.6047` edge `0.0002` maxDD `-0.2674`
- `market_context_high->fx_24h` score `-0.3009` n `83` status `ready` deltaP `9.283` edge `0.0101` maxDD `-2.5119`
- `market_context_high->fx_4h` score `-0.5104` n `101` status `ready` deltaP `1.7931` edge `-0.0064` maxDD `-1.3462`
- `market_context_high->index_1h` score `-0.5992` n `113` status `ready` deltaP `-3.4232` edge `-0.0028` maxDD `-0.4295`
- `market_context_high->commodity_1h` score `-0.8541` n `113` status `ready` deltaP `-1.7898` edge `-0.0031` maxDD `-1.1581`
- `market_context_high->equity_1h` score `-0.9909` n `113` status `ready` deltaP `-2.1422` edge `-0.0197` maxDD `-3.7783`
- `market_context_high->metal_1h` score `-1.1505` n `113` status `ready` deltaP `-4.2685` edge `-0.0047` maxDD `-1.0176`
- `market_context_high->metal_4h` score `-1.1776` n `101` status `ready` deltaP `-3.3114` edge `0.001` maxDD `-0.8313`
- `market_context_high->equity_4h` score `-1.2236` n `101` status `ready` deltaP `-2.3243` edge `0.0623` maxDD `-6.9605`
- `market_context_high->commodity_4h` score `-1.6607` n `101` status `ready` deltaP `-15.5744` edge `0.0255` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.7141` n `113` status `ready` deltaP `-6.514` edge `0.0225` maxDD `-13.2394`
- `market_context_high->crypto_major_4h` score `-1.7505` n `101` status `ready` deltaP `6.899` edge `0.2067` maxDD `-24.836`
- `market_context_high->metal_24h` score `-1.7987` n `83` status `ready` deltaP `-0.7279` edge `-0.1161` maxDD `-1.7725`
- `market_context_high->index_4h` score `-1.8486` n `101` status `ready` deltaP `-10.1696` edge `0.0056` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.8395` n `113` status `ready` deltaP `-9.1158` edge `-0.0469` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-7.9122` n `101` status `ready` deltaP `-8.1079` edge `-0.161` maxDD `-52.6129`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

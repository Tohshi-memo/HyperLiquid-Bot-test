# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T12:07:23.835092+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `88`

- Symbol pattern count: `9059`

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

- `market_context_high->equity_24h` score `0.9483` n `57` status `ready` deltaP `12.628` edge `0.0145` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `0.3358` n `57` status `ready` deltaP `28.5179` edge `0.0086` maxDD `-10.1198`
- `market_context_high->fx_1h` score `0.247` n `87` status `ready` deltaP `7.9204` edge `0.001` maxDD `-0.1042`
- `market_context_high->fx_24h` score `0.2395` n `57` status `ready` deltaP `10.2705` edge `0.0026` maxDD `-0.8958`
- `market_context_high->index_24h` score `0.1337` n `57` status `ready` deltaP `10.371` edge `-0.0053` maxDD `-0.2158`
- `market_context_high->fx_4h` score `0.0852` n `76` status `ready` deltaP `5.9691` edge `0.0069` maxDD `-0.1673`
- `market_context_high->commodity_1h` score `-0.3411` n `87` status `ready` deltaP `-0.5747` edge `0.0072` maxDD `-0.4347`
- `market_context_high->metal_1h` score `-0.3567` n `87` status `ready` deltaP `1.6226` edge `-0.0007` maxDD `-0.4674`
- `market_context_high->metal_4h` score `-0.4307` n `76` status `ready` deltaP `1.7731` edge `0.0058` maxDD `-0.4934`
- `market_context_high->metal_24h` score `-0.5422` n `57` status `ready` deltaP `5.5739` edge `-0.0268` maxDD `-1.0563`
- `market_context_high->index_1h` score `-0.6368` n `87` status `ready` deltaP `-3.7718` edge `-0.0053` maxDD `-0.4295`
- `market_context_high->equity_1h` score `-1.0004` n `87` status `ready` deltaP `-0.5695` edge `-0.0314` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-2.1916` n `87` status `ready` deltaP `-6.3218` edge `-0.04` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-2.2083` n `76` status `ready` deltaP `-19.2635` edge `0.0031` maxDD `-2.9572`
- `market_context_high->equity_4h` score `-3.6275` n `76` status `ready` deltaP `-16.303` edge `-0.1527` maxDD `-6.9605`
- `market_context_high->index_4h` score `-4.0213` n `76` status `ready` deltaP `-20.9563` edge `-0.0206` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-5.3305` n `87` status `ready` deltaP `-9.7271` edge `-0.123` maxDD `-16.8423`
- `market_context_high->crypto_major_4h` score `-9.2669` n `76` status `ready` deltaP `-9.4833` edge `-0.2319` maxDD `-24.836`
- `market_context_high->crypto_alt_4h` score `-18.8765` n `76` status `ready` deltaP `-28.6665` edge `-0.5826` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-23.4809` n `57` status `ready` deltaP `-36.3304` edge `-0.7504` maxDD `-60.4644`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

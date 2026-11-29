# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T09:07:27.067479+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `8650`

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

- `market_context_high->equity_24h` score `3.034` n `45` status `ready` deltaP `15.2083` edge `0.1705` maxDD `-0.1909`
- `market_context_high->metal_24h` score `1.5512` n `45` status `ready` deltaP `21.7361` edge `0.0027` maxDD `-0.1341`
- `market_context_high->fx_1h` score `0.6997` n `76` status `ready` deltaP `11.8421` edge `0.0015` maxDD `-0.1042`
- `market_context_high->fx_4h` score `0.1351` n `72` status `ready` deltaP `6.4871` edge `0.0076` maxDD `-0.1673`
- `market_context_high->commodity_24h` score `0.0687` n `45` status `ready` deltaP `27.3263` edge `-0.0177` maxDD `-10.1198`
- `market_context_high->metal_1h` score `-0.0267` n `76` status `ready` deltaP `4.2468` edge `0.0006` maxDD `-0.2536`
- `market_context_high->fx_24h` score `-0.0921` n `45` status `ready` deltaP `5.8333` edge `-0.0062` maxDD `-0.8958`
- `market_context_high->index_24h` score `-0.1642` n `45` status `ready` deltaP `4.7569` edge `0.0073` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.22` n `76` status `ready` deltaP `0.0` edge `0.0064` maxDD `-0.4347`
- `market_context_high->metal_4h` score `-0.502` n `72` status `ready` deltaP `3.2521` edge `0.0087` maxDD `-0.4441`
- `market_context_high->index_1h` score `-0.6108` n `76` status `ready` deltaP `-3.5298` edge `-0.0051` maxDD `-0.3073`
- `market_context_high->equity_1h` score `-0.7139` n `76` status `ready` deltaP `1.0716` edge `-0.0309` maxDD `-2.7552`
- `market_context_high->crypto_major_1h` score `-2.0532` n `76` status `ready` deltaP `-6.7286` edge `-0.0519` maxDD `-10.651`
- `market_context_high->commodity_4h` score `-2.1529` n `72` status `ready` deltaP `-18.1063` edge `0.0025` maxDD `-2.9572`
- `market_context_high->equity_4h` score `-3.6308` n `72` status `ready` deltaP `-16.9377` edge `-0.1489` maxDD `-6.9605`
- `market_context_high->index_4h` score `-4.1393` n `72` status `ready` deltaP `-22.3407` edge `-0.0212` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-5.0693` n `76` status `ready` deltaP `-10.4318` edge `-0.1297` maxDD `-14.1889`
- `market_context_high->crypto_major_4h` score `-8.7697` n `72` status `ready` deltaP `-8.2656` edge `-0.2252` maxDD `-22.7068`
- `market_context_high->crypto_alt_4h` score `-18.5677` n `72` status `ready` deltaP `-28.6246` edge `-0.597` maxDD `-49.4247`
- `market_context_high->crypto_major_24h` score `-19.5025` n `45` status `ready` deltaP `-35.1388` edge `-0.6791` maxDD `-44.2816`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

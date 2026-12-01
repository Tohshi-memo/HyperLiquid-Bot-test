# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-01T12:22:27.050486+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8064`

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

- `market_context_high->unknown_4h` score `42.1442` n `116` status `ready` deltaP `0.8674` edge `3.5129` maxDD `-0.2001`
- `market_context_high->commodity_24h` score `1.7455` n `92` status `ready` deltaP `27.0607` edge `0.0574` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.367` n `116` status `ready` deltaP `11.1295` edge `0.0012` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.2272` n `116` status `ready` deltaP `6.5496` edge `-0.0018` maxDD `-1.3462`
- `market_context_high->commodity_1h` score `-0.5649` n `116` status `ready` deltaP `-1.7964` edge `-0.0043` maxDD `-1.1581`
- `market_context_high->index_24h` score `-0.5807` n `92` status `ready` deltaP `2.5815` edge `-0.0129` maxDD `-0.2158`
- `market_context_high->index_1h` score `-0.6306` n `116` status `ready` deltaP `-3.8922` edge `-0.0037` maxDD `-0.4295`
- `market_context_high->fx_24h` score `-0.7979` n `92` status `ready` deltaP `10.7564` edge `0.0057` maxDD `-5.0429`
- `market_context_high->metal_1h` score `-0.9094` n `116` status `ready` deltaP `-6.37` edge `-0.0114` maxDD `-1.0176`
- `market_context_high->crypto_major_4h` score `-0.9375` n `116` status `ready` deltaP `9.2883` edge `0.295` maxDD `-24.836`
- `market_context_high->equity_1h` score `-1.1321` n `116` status `ready` deltaP `-2.5759` edge `-0.0349` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-1.4113` n `116` status `ready` deltaP `-11.1544` edge `0.028` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.6434` n `116` status `ready` deltaP `-5.5441` edge `0.0251` maxDD `-13.2394`
- `market_context_high->equity_4h` score `-1.6465` n `116` status `ready` deltaP `-0.9777` edge `-0.0009` maxDD `-6.9605`
- `market_context_high->index_4h` score `-1.7985` n `116` status `ready` deltaP `-8.5313` edge `0.0011` maxDD `-0.984`
- `market_context_high->metal_4h` score `-2.3252` n `116` status `ready` deltaP `-10.45` edge `-0.0309` maxDD `-2.1226`
- `market_context_high->crypto_alt_1h` score `-2.7853` n `116` status `ready` deltaP `-8.5846` edge `-0.0435` maxDD `-16.8423`
- `market_context_high->metal_24h` score `-3.7689` n `92` status `ready` deltaP `-8.8844` edge `-0.2425` maxDD `-7.5166`
- `market_context_high->equity_24h` score `-4.4219` n `92` status `ready` deltaP `5.1857` edge `-0.3834` maxDD `-0.2397`
- `market_context_high->crypto_alt_4h` score `-6.7827` n `116` status `ready` deltaP `-3.5481` edge `-0.0466` maxDD `-52.6129`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

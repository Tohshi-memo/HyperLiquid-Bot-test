# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-01T00:37:25.914047+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8078`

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

- `market_context_high->unknown_4h` score `16.7135` n `105` status `ready` deltaP `1.4489` edge `1.3898` maxDD `-0.2001`
- `market_context_high->equity_24h` score `2.6161` n `87` status `ready` deltaP `12.5958` edge `0.1537` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `1.6057` n `87` status `ready` deltaP `24.4193` edge `0.0255` maxDD `-2.0255`
- `market_context_high->index_24h` score `0.623` n `87` status `ready` deltaP `9.9916` edge `0.038` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.3262` n `114` status `ready` deltaP `10.4186` edge `0.0007` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.4842` n `105` status `ready` deltaP `2.1922` edge `-0.0057` maxDD `-1.3462`
- `market_context_high->index_1h` score `-0.5509` n `114` status `ready` deltaP `-2.6736` edge `-0.0016` maxDD `-0.4295`
- `market_context_high->fx_24h` score `-0.6893` n `87` status `ready` deltaP `7.6509` edge `0.002` maxDD `-3.6439`
- `market_context_high->metal_1h` score `-0.7256` n `114` status `ready` deltaP `-4.0656` edge `-0.0032` maxDD `-1.0176`
- `market_context_high->commodity_1h` score `-0.8055` n `114` status `ready` deltaP `-1.1976` edge `-0.003` maxDD `-1.1581`
- `market_context_high->equity_1h` score `-0.8822` n `114` status `ready` deltaP `-1.2816` edge `-0.0115` maxDD `-3.7783`
- `market_context_high->equity_4h` score `-1.0921` n `105` status `ready` deltaP `-1.0104` edge `0.0704` maxDD `-6.9605`
- `market_context_high->crypto_major_4h` score `-1.2099` n `105` status `ready` deltaP `8.2506` edge `0.267` maxDD `-24.836`
- `market_context_high->metal_4h` score `-1.4215` n `105` status `ready` deltaP `-5.0088` edge `-0.0037` maxDD `-1.1763`
- `market_context_high->crypto_major_1h` score `-1.6103` n `114` status `ready` deltaP `-5.7333` edge `0.0306` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.6127` n `105` status `ready` deltaP `-14.457` edge `0.0242` maxDD `-1.0997`
- `market_context_high->index_4h` score `-1.8141` n `105` status `ready` deltaP `-9.5819` edge `0.0061` maxDD `-0.984`
- `market_context_high->metal_24h` score `-2.4348` n `87` status `ready` deltaP `-3.6638` edge `-0.1474` maxDD `-4.2267`
- `market_context_high->crypto_alt_1h` score `-2.7259` n `114` status `ready` deltaP `-8.1311` edge `-0.0389` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-7.332` n `105` status `ready` deltaP `-6.3415` edge `-0.0984` maxDD `-52.6129`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

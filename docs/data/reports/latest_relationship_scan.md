# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T21:22:23.611635+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `3973`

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

- `market_context_high->unknown_4h` score `982.9523` n `51` status `ready` deltaP `3.6585` edge `81.8883` maxDD `0.0`
- `market_context_high->unknown_1h` score `238.9287` n `51` status `ready` deltaP `3.4137` edge `19.8966` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `66.8088` n `51` status `ready` deltaP `68.0556` edge `5.1137` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `58.6663` n `51` status `ready` deltaP `65.7986` edge `4.4502` maxDD `0.0`
- `market_context_high->equity_24h` score `27.6473` n `51` status `ready` deltaP `37.3264` edge `2.0551` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `24.6645` n `51` status `ready` deltaP `51.0193` edge `1.7739` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `19.6447` n `51` status `ready` deltaP `46.8825` edge `1.3823` maxDD `-3.2901`
- `market_context_high->equity_4h` score `7.7475` n `51` status `ready` deltaP `33.7937` edge `0.4482` maxDD `-1.229`
- `market_context_high->commodity_24h` score `6.1996` n `51` status `ready` deltaP `41.5748` edge `0.61` maxDD `-3.3879`
- `market_context_high->index_24h` score `5.903` n `51` status `ready` deltaP `37.8472` edge `0.2396` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `1.973` n `51` status `ready` deltaP `10.7403` edge `0.3017` maxDD `-6.9613`
- `market_context_high->index_4h` score `1.834` n `51` status `ready` deltaP `18.3913` edge `0.0579` maxDD `-0.214`
- `market_context_high->crypto_alt_1h` score `1.5034` n `51` status `ready` deltaP `7.4322` edge `0.2397` maxDD `-5.387`
- `news_risk_high->crypto_major_1h` score `0.6908` n `34` status `ready` deltaP `2.8971` edge `0.16` maxDD `-7.7401`
- `market_context_high->commodity_4h` score `0.6162` n `51` status `ready` deltaP `7.4247` edge `0.0781` maxDD `-1.0997`
- `news_risk_high->metal_1h` score `0.5508` n `34` status `ready` deltaP `10.4174` edge `0.0029` maxDD `-0.116`
- `market_context_high->fx_1h` score `0.3024` n `51` status `ready` deltaP `7.8813` edge `0.001` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.2864` n `51` status `ready` deltaP `8.5814` edge `-0.0107` maxDD `-1.2965`
- `news_risk_high->commodity_1h` score `-0.2957` n `34` status `ready` deltaP `-2.589` edge `0.0021` maxDD `-0.1532`
- `news_risk_high->fx_1h` score `-0.3577` n `34` status `ready` deltaP `-3.8834` edge `0.0057` maxDD `-0.0539`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

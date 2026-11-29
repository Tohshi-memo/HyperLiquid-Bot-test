# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T13:52:31.674024+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `88`

- Symbol pattern count: `9051`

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

- `market_context_high->equity_24h` score `1.3065` n `64` status `ready` deltaP `14.9306` edge `0.029` maxDD `-0.2397`
- `market_context_high->fx_24h` score `0.4003` n `64` status `ready` deltaP `12.6736` edge `0.0072` maxDD `-0.8958`
- `market_context_high->commodity_24h` score `0.362` n `64` status `ready` deltaP `28.6458` edge `0.0111` maxDD `-10.1198`
- `market_context_high->index_24h` score `0.3436` n `64` status `ready` deltaP `12.5` edge `-0.002` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.2462` n `87` status `ready` deltaP `7.9204` edge `0.0009` maxDD `-0.1042`
- `market_context_high->fx_4h` score `-0.0332` n `83` status `ready` deltaP `4.3693` edge `0.0062` maxDD `-0.1673`
- `market_context_high->commodity_1h` score `-0.3388` n `87` status `ready` deltaP `-0.5747` edge `0.0075` maxDD `-0.4347`
- `market_context_high->metal_1h` score `-0.3823` n `87` status `ready` deltaP `1.1735` edge `-0.001` maxDD `-0.4674`
- `market_context_high->metal_4h` score `-0.4492` n `83` status `ready` deltaP `1.6695` edge `0.0049` maxDD `-0.5561`
- `market_context_high->index_1h` score `-0.6454` n `87` status `ready` deltaP `-3.9215` edge `-0.0054` maxDD `-0.4295`
- `market_context_high->metal_24h` score `-0.9824` n `64` status `ready` deltaP `2.0833` edge `-0.0351` maxDD `-1.3792`
- `market_context_high->equity_1h` score `-1.0612` n `87` status `ready` deltaP `-1.1683` edge `-0.0352` maxDD `-3.7783`
- `market_context_high->index_4h` score `-2.255` n `83` status `ready` deltaP `-15.0749` edge `-0.0138` maxDD `-0.984`
- `market_context_high->crypto_major_1h` score `-2.2765` n `87` status `ready` deltaP `-6.7709` edge `-0.0479` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-2.3284` n `83` status `ready` deltaP `-21.4829` edge `0.0025` maxDD `-2.9572`
- `market_context_high->equity_4h` score `-4.5677` n `83` status `ready` deltaP `-11.1702` edge `-0.1025` maxDD `-6.9605`
- `market_context_high->crypto_major_4h` score `-4.9024` n `83` status `ready` deltaP `-3.8238` edge `-0.1259` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.478` n `87` status `ready` deltaP `-10.3259` edge `-0.1313` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-16.8656` n `83` status `ready` deltaP `-21.606` edge `-0.4621` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-22.4976` n `64` status `ready` deltaP `-32.2917` edge `-0.6422` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

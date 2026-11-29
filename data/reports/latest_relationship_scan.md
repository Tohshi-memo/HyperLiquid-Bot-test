# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T20:22:25.318590+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `88`

- Symbol pattern count: `9078`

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

- `market_context_high->equity_24h` score `3.6203` n `70` status `ready` deltaP `16.5377` edge `0.2111` maxDD `-0.2397`
- `market_context_high->index_24h` score `0.6719` n `70` status `ready` deltaP `13.9335` edge `0.0158` maxDD `-0.2158`
- `market_context_high->commodity_24h` score `0.6707` n `70` status `ready` deltaP `27.9265` edge `0.0081` maxDD `-6.9966`
- `market_context_high->fx_24h` score `0.6323` n `70` status `ready` deltaP `15.0347` edge `0.0106` maxDD `-0.7152`
- `market_context_high->fx_1h` score `0.3422` n `85` status `ready` deltaP `9.7217` edge `0.0012` maxDD `-0.1042`
- `market_context_high->fx_4h` score `0.096` n `85` status `ready` deltaP `6.2087` edge `0.0062` maxDD `-0.1673`
- `market_context_high->metal_1h` score `-0.3843` n `85` status `ready` deltaP `1.1659` edge `-0.0012` maxDD `-0.4674`
- `market_context_high->commodity_1h` score `-0.4552` n `85` status `ready` deltaP `-2.6629` edge `0.0065` maxDD `-0.4347`
- `market_context_high->index_1h` score `-0.677` n `85` status `ready` deltaP `-4.4382` edge `-0.006` maxDD `-0.4295`
- `market_context_high->metal_24h` score `-0.6857` n `70` status `ready` deltaP `5.1637` edge `-0.0176` maxDD `-1.3792`
- `market_context_high->metal_4h` score `-0.851` n `85` status `ready` deltaP `0.2403` edge `0.0011` maxDD `-0.5561`
- `market_context_high->equity_1h` score `-1.2116` n `85` status `ready` deltaP `-3.1754` edge `-0.0411` maxDD `-3.7783`
- `market_context_high->index_4h` score `-2.2904` n `85` status `ready` deltaP `-16.0114` edge `-0.0121` maxDD `-0.984`
- `market_context_high->commodity_4h` score `-2.3633` n `85` status `ready` deltaP `-24.0316` edge `0.0059` maxDD `-2.2273`
- `market_context_high->crypto_major_1h` score `-2.4811` n `85` status `ready` deltaP `-8.695` edge `-0.0613` maxDD `-13.2394`
- `market_context_high->equity_4h` score `-4.2438` n `85` status `ready` deltaP `-10.391` edge `-0.0807` maxDD `-6.9605`
- `market_context_high->crypto_major_4h` score `-4.4738` n `85` status `ready` deltaP `-4.2073` edge `-0.0684` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.8654` n `85` status `ready` deltaP `-13.0381` edge `-0.1455` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-16.3601` n `85` status `ready` deltaP `-23.1169` edge `-0.4099` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-18.1282` n `70` status `ready` deltaP `-25.0596` edge `-0.3263` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

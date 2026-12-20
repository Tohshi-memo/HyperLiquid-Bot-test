# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T00:37:28.914712+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `8413`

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

- `news_risk_high->unknown_4h` score `772.1946` n `46` status `ready` deltaP `8.8746` edge `64.2976` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `222.2791` n `39` status `ready` deltaP `-2.3104` edge `18.5484` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `49.7574` n `46` status `ready` deltaP `9.1122` edge `4.1028` maxDD `-0.7014`
- `market_context_high->commodity_4h` score `1.2584` n `52` status `ready` deltaP `13.098` edge `0.0415` maxDD `-0.2499`
- `news_risk_high->fx_4h` score `1.2405` n `46` status `ready` deltaP `19.9496` edge `0.005` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `1.2168` n `39` status `ready` deltaP `27.9648` edge `-0.0042` maxDD `-0.4321`
- `news_risk_high->metal_1h` score `0.6944` n `46` status `ready` deltaP `12.1453` edge `0.0026` maxDD `-0.056`
- `market_context_high->commodity_1h` score `0.6242` n `64` status `ready` deltaP `9.4405` edge `0.0142` maxDD `-0.3427`
- `market_context_high->fx_4h` score `0.5297` n `52` status `ready` deltaP `17.1904` edge `0.0002` maxDD `-0.4183`
- `news_risk_high->metal_4h` score `0.2833` n `46` status `ready` deltaP `7.9733` edge `0.0088` maxDD `-0.0677`
- `news_risk_high->commodity_4h` score `0.2205` n `46` status `ready` deltaP `10.7569` edge `-0.0103` maxDD `-0.3182`
- `market_context_high->crypto_alt_1h` score `-0.2371` n `64` status `ready` deltaP `8.7762` edge `-0.0154` maxDD `-3.5473`
- `market_context_high->fx_1h` score `-0.3004` n `64` status `ready` deltaP `1.8619` edge `-0.0045` maxDD `-0.3812`
- `market_context_high->index_4h` score `-0.5703` n `52` status `ready` deltaP `-0.2697` edge `0.007` maxDD `-0.2659`
- `news_risk_high->fx_1h` score `-0.6242` n `46` status `ready` deltaP `-6.2223` edge `0.0001` maxDD `-0.0917`
- `market_context_high->metal_1h` score `-0.7567` n `64` status `ready` deltaP `-2.4607` edge `-0.006` maxDD `-0.5858`
- `market_context_high->equity_4h` score `-0.807` n `52` status `ready` deltaP `-2.5562` edge `0.0184` maxDD `-2.386`
- `market_context_high->index_1h` score `-1.4425` n `64` status `ready` deltaP `-9.5434` edge `-0.0068` maxDD `-0.3165`
- `market_context_high->equity_1h` score `-1.5553` n `64` status `ready` deltaP `-2.5636` edge `-0.0546` maxDD `-1.967`
- `news_risk_high->index_1h` score `-1.6189` n `46` status `ready` deltaP `-11.9891` edge `-0.0068` maxDD `-0.1878`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

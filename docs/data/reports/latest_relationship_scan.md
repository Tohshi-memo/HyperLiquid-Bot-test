# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T04:22:49.431576+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `10718`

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

- `news_risk_high->unknown_4h` score `718.0474` n `39` status `ready` deltaP `-0.3752` edge `59.847` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `619.3744` n `46` status `ready` deltaP `3.125` edge `51.5937` maxDD `0.0`
- `market_context_high->unknown_4h` score `305.2954` n `51` status `ready` deltaP `7.3171` edge `25.3925` maxDD `0.0`
- `market_context_high->unknown_1h` score `78.1227` n `51` status `ready` deltaP `2.7563` edge `6.4989` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `15.6365` n `46` status `ready` deltaP `33.839` edge `1.1035` maxDD `-0.7506`
- `market_context_high->equity_24h` score `15.3134` n `46` status `ready` deltaP `30.9028` edge `1.0701` maxDD `0.0`
- `market_context_high->crypto_major_24h` score `11.6993` n `46` status `ready` deltaP `22.4487` edge `0.9058` maxDD `-5.108`
- `market_context_high->metal_24h` score `3.5699` n `46` status `ready` deltaP `25.9963` edge `0.1712` maxDD `-1.0949`
- `market_context_high->index_24h` score `3.4629` n `46` status `ready` deltaP `29.5894` edge `0.1006` maxDD `-0.0763`
- `market_context_high->fx_4h` score `2.3` n `51` status `ready` deltaP `28.3895` edge `0.0237` maxDD `-0.0372`
- `market_context_high->metal_4h` score `2.1651` n `51` status `ready` deltaP `19.9784` edge `0.0695` maxDD `-0.1143`
- `market_context_high->crypto_alt_1h` score `1.9372` n `51` status `ready` deltaP `15.8888` edge `0.0981` maxDD `-2.0741`
- `news_risk_high->metal_4h` score `1.6259` n `39` status `ready` deltaP `21.1851` edge `0.0284` maxDD `-0.0649`
- `market_context_high->crypto_major_4h` score `1.3599` n `51` status `ready` deltaP `4.0292` edge `0.413` maxDD `-13.5743`
- `market_context_high->crypto_alt_4h` score `1.1917` n `51` status `ready` deltaP `9.0179` edge `0.1791` maxDD `-3.5821`
- `news_risk_high->commodity_4h` score `1.1449` n `39` status `ready` deltaP `18.453` edge `0.0569` maxDD `-0.3182`
- `market_context_high->fx_24h` score `1.0093` n `46` status `ready` deltaP `21.7467` edge `0.0216` maxDD `-0.3081`
- `market_context_high->crypto_major_1h` score `0.8968` n `51` status `ready` deltaP `6.7277` edge `0.138` maxDD `-2.4297`
- `news_risk_high->fx_4h` score `0.8552` n `39` status `ready` deltaP `15.2674` edge `0.0041` maxDD `-0.1029`
- `market_context_high->fx_1h` score `0.4307` n `51` status `ready` deltaP `11.0837` edge `0.0031` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

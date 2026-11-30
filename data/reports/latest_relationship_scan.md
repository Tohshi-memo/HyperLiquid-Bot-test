# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T23:52:31.466602+00:00`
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

- `market_context_high->unknown_4h` score `20.8742` n `102` status `ready` deltaP `1.3929` edge `1.7369` maxDD `-0.2001`
- `market_context_high->equity_24h` score `2.4636` n `84` status `ready` deltaP `12.624` edge `0.1408` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `2.2072` n `84` status `ready` deltaP `27.1825` edge `0.0339` maxDD `-1.1614`
- `market_context_high->index_24h` score `0.6084` n `84` status `ready` deltaP `10.0199` edge `0.0366` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.2989` n `114` status `ready` deltaP `9.9695` edge `0.0002` maxDD `-0.2674`
- `market_context_high->fx_24h` score `-0.3979` n `84` status `ready` deltaP `8.8542` edge `0.008` maxDD `-2.7769`
- `market_context_high->fx_4h` score `-0.4821` n `102` status `ready` deltaP `2.3075` edge `-0.0062` maxDD `-1.3462`
- `market_context_high->index_1h` score `-0.5719` n `114` status `ready` deltaP `-2.973` edge `-0.0023` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.7591` n `114` status `ready` deltaP `-4.5147` edge `-0.0045` maxDD `-1.0176`
- `market_context_high->commodity_1h` score `-0.8175` n `114` status `ready` deltaP `-1.3473` edge `-0.003` maxDD `-1.1581`
- `market_context_high->equity_1h` score `-0.9407` n `114` status `ready` deltaP `-1.7307` edge `-0.016` maxDD `-3.7783`
- `market_context_high->equity_4h` score `-1.1878` n `102` status `ready` deltaP `-1.9817` edge `0.0646` maxDD `-6.9605`
- `market_context_high->metal_4h` score `-1.2283` n `102` status `ready` deltaP `-3.7483` edge `0.0` maxDD `-0.856`
- `market_context_high->crypto_major_4h` score `-1.598` n `102` status `ready` deltaP `7.2513` edge `0.2239` maxDD `-24.836`
- `market_context_high->commodity_4h` score `-1.6348` n `102` status `ready` deltaP `-15.0765` edge `0.0255` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.6648` n `114` status `ready` deltaP `-6.1824` edge `0.0266` maxDD `-13.2394`
- `market_context_high->index_4h` score `-1.8177` n `102` status `ready` deltaP `-9.6066` edge `0.0058` maxDD `-0.984`
- `market_context_high->metal_24h` score `-1.9523` n `84` status `ready` deltaP `-1.4881` edge `-0.1236` maxDD `-2.3416`
- `market_context_high->crypto_alt_1h` score `-2.7718` n `114` status `ready` deltaP `-8.5802` edge `-0.0418` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-7.7362` n `102` status `ready` deltaP `-7.6488` edge `-0.1415` maxDD `-52.6129`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

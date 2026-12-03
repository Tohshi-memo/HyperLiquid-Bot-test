# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-03T07:22:25.960619+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8740`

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

- `market_context_high->unknown_4h` score `278.165` n `116` status `ready` deltaP `0.8674` edge `23.1813` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `4.123` n `116` status `ready` deltaP `34.0996` edge `0.2086` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.4254` n `116` status `ready` deltaP `12.0277` edge `0.0027` maxDD `-0.2674`
- `market_context_high->crypto_major_4h` score `0.369` n `116` status `ready` deltaP `13.0992` edge `0.4371` maxDD `-24.836`
- `market_context_high->equity_24h` score `0.1526` n `116` status `ready` deltaP `8.2316` edge `-0.0225` maxDD `-0.2397`
- `market_context_high->fx_4h` score `0.0961` n `116` status `ready` deltaP `11.7325` edge `0.0051` maxDD `-1.3462`
- `market_context_high->fx_24h` score `0.0915` n `116` status `ready` deltaP `22.1744` edge `0.0436` maxDD `-5.0429`
- `market_context_high->index_24h` score `-0.2467` n `116` status `ready` deltaP `3.8913` edge `0.0062` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.5695` n `116` status `ready` deltaP `-1.7964` edge `-0.0049` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6945` n `116` status `ready` deltaP `-4.9401` edge `-0.0049` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-1.0138` n `116` status `ready` deltaP `-7.4179` edge `-0.0178` maxDD `-1.0176`
- `market_context_high->crypto_major_1h` score `-1.1803` n `116` status `ready` deltaP `-2.8495` edge `0.0665` maxDD `-13.2394`
- `market_context_high->equity_1h` score `-1.3355` n `116` status `ready` deltaP `-4.2226` edge `-0.05` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-1.3945` n `116` status `ready` deltaP `-9.63` edge `0.02` maxDD `-1.0997`
- `market_context_high->index_4h` score `-2.1703` n `116` status `ready` deltaP `-14.7813` edge `-0.0049` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.3968` n `116` status `ready` deltaP `-5.5509` edge `-0.0666` maxDD `-6.9605`
- `market_context_high->crypto_alt_1h` score `-2.5101` n `116` status `ready` deltaP `-8.7343` edge `-0.0081` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-3.0004` n `116` status `ready` deltaP `-15.7853` edge `-0.0516` maxDD `-2.1226`
- `market_context_high->crypto_major_24h` score `-3.4347` n `116` status `ready` deltaP `6.7469` edge `0.532` maxDD `-63.3858`
- `market_context_high->metal_24h` score `-5.0963` n `116` status `ready` deltaP `-1.4667` edge `-0.2317` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

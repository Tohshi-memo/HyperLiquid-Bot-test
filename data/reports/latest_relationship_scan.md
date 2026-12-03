# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-03T05:07:33.518797+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8622`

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

- `market_context_high->unknown_4h` score `257.335` n `116` status `ready` deltaP `0.5625` edge `21.4475` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.8768` n `116` status `ready` deltaP `32.5371` edge `0.1985` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.4348` n `116` status `ready` deltaP `12.1774` edge `0.0029` maxDD `-0.2674`
- `market_context_high->fx_4h` score `0.0495` n `116` status `ready` deltaP `10.9703` edge `0.0042` maxDD `-1.3462`
- `market_context_high->crypto_major_4h` score `0.0427` n `116` status `ready` deltaP `12.7944` edge `0.3973` maxDD `-24.836`
- `market_context_high->fx_24h` score `-0.0042` n `116` status `ready` deltaP `20.7855` edge `0.0406` maxDD `-5.0429`
- `market_context_high->equity_24h` score `-0.0502` n `116` status `ready` deltaP `8.2316` edge `-0.0394` maxDD `-0.2397`
- `market_context_high->index_24h` score `-0.2623` n `116` status `ready` deltaP `3.8913` edge `0.0049` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.5594` n `116` status `ready` deltaP `-1.7964` edge `-0.0036` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.7007` n `116` status `ready` deltaP `-5.0898` edge `-0.0047` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.9811` n `116` status `ready` deltaP `-7.1185` edge `-0.0156` maxDD `-1.0176`
- `market_context_high->crypto_major_1h` score `-1.3098` n `116` status `ready` deltaP `-3.1489` edge `0.0519` maxDD `-13.2394`
- `market_context_high->equity_1h` score `-1.3269` n `116` status `ready` deltaP `-4.3723` edge `-0.0479` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-1.4151` n `116` status `ready` deltaP `-10.0873` edge `0.0204` maxDD `-1.0997`
- `market_context_high->index_4h` score `-2.1221` n `116` status `ready` deltaP `-14.0191` edge `-0.0038` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.2767` n `116` status `ready` deltaP `-4.6362` edge `-0.0573` maxDD `-6.9605`
- `market_context_high->crypto_alt_1h` score `-2.631` n `116` status `ready` deltaP `-9.0337` edge `-0.0216` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.924` n `116` status `ready` deltaP `-15.1756` edge `-0.0493` maxDD `-2.1226`
- `market_context_high->crypto_major_24h` score `-4.37` n `116` status `ready` deltaP `5.1844` edge `0.4225` maxDD `-63.3858`
- `market_context_high->metal_24h` score `-5.0999` n `116` status `ready` deltaP `-1.4667` edge `-0.232` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

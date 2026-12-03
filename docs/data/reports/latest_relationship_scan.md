# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-03T03:22:42.372502+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8235`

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

- `market_context_high->unknown_4h` score `289.4062` n `116` status `ready` deltaP `0.5625` edge `24.1201` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.7412` n `116` status `ready` deltaP `31.3219` edge `0.1953` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.4184` n `116` status `ready` deltaP `11.878` edge `0.0028` maxDD `-0.2674`
- `market_context_high->crypto_major_4h` score `0.1205` n `116` status `ready` deltaP `13.4041` edge `0.4032` maxDD `-24.836`
- `market_context_high->equity_24h` score `-0.001` n `116` status `ready` deltaP `8.2316` edge `-0.0353` maxDD `-0.2397`
- `market_context_high->fx_4h` score `-0.0121` n `116` status `ready` deltaP `10.0557` edge `0.0024` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.0884` n `116` status `ready` deltaP `19.5702` edge `0.0379` maxDD `-5.0429`
- `market_context_high->index_24h` score `-0.2623` n `116` status `ready` deltaP `3.8913` edge `0.0049` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.5594` n `116` status `ready` deltaP `-1.7964` edge `-0.0036` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.7077` n `116` status `ready` deltaP `-5.2395` edge `-0.0046` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-1.02` n `116` status `ready` deltaP `-7.7173` edge `-0.0166` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-1.2809` n `116` status `ready` deltaP `-3.9232` edge `-0.045` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-1.3464` n `116` status `ready` deltaP `-3.4483` edge `0.0492` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.4027` n `116` status `ready` deltaP `-10.0873` edge `0.022` maxDD `-1.0997`
- `market_context_high->equity_4h` score `-2.0168` n `116` status `ready` deltaP `-3.5692` edge `-0.0311` maxDD `-6.9605`
- `market_context_high->index_4h` score `-2.0432` n `116` status `ready` deltaP `-12.9521` edge `-0.0008` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.6123` n `116` status `ready` deltaP `-8.7343` edge `-0.0212` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.7631` n `116` status `ready` deltaP `-14.1085` edge `-0.043` maxDD `-2.1226`
- `market_context_high->crypto_major_24h` score `-4.7663` n `116` status `ready` deltaP `3.9691` edge `0.3798` maxDD `-63.3858`
- `market_context_high->metal_24h` score `-5.0399` n `116` status `ready` deltaP `-1.4667` edge `-0.227` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

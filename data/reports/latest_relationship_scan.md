# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-01T21:07:41.375643+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7720`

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

- `market_context_high->unknown_4h` score `154.8272` n `116` status `ready` deltaP `0.41` edge `12.9062` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.3918` n `107` status `ready` deltaP `28.8892` edge `0.1824` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.3382` n `116` status `ready` deltaP `10.5307` edge `0.0015` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.1695` n `116` status `ready` deltaP `7.4642` edge `-0.0005` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.4673` n `107` status `ready` deltaP `14.7293` edge `0.0216` maxDD `-5.0429`
- `market_context_high->commodity_1h` score `-0.5883` n `116` status `ready` deltaP `-1.9461` edge `-0.0063` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6672` n `116` status `ready` deltaP `-4.491` edge `-0.0044` maxDD `-0.4295`
- `market_context_high->crypto_major_4h` score `-0.9223` n `116` status `ready` deltaP `9.7456` edge `0.2939` maxDD `-24.836`
- `market_context_high->metal_1h` score `-0.9242` n `116` status `ready` deltaP `-6.37` edge `-0.0133` maxDD `-1.0176`
- `market_context_high->index_24h` score `-1.1821` n `107` status `ready` deltaP `-1.6664` edge `-0.0347` maxDD `-0.2158`
- `market_context_high->equity_1h` score `-1.2786` n `116` status `ready` deltaP `-3.1747` edge `-0.0497` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-1.4842` n `116` status `ready` deltaP `-10.5446` edge `0.0146` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.6551` n `116` status `ready` deltaP `-5.2447` edge `0.0216` maxDD `-13.2394`
- `market_context_high->index_4h` score `-1.9574` n `116` status `ready` deltaP `-11.1228` edge `-0.002` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.2854` n `116` status `ready` deltaP `-3.874` edge `-0.0635` maxDD `-6.9605`
- `market_context_high->metal_4h` score `-2.417` n `116` status `ready` deltaP `-10.9073` edge `-0.0355` maxDD `-2.1226`
- `market_context_high->crypto_alt_1h` score `-2.872` n `116` status `ready` deltaP `-9.3331` edge `-0.0505` maxDD `-16.7721`
- `market_context_high->metal_24h` score `-6.3505` n `107` status `ready` deltaP `-10.4994` edge `-0.276` maxDD `-7.6573`
- `market_context_high->equity_24h` score `-6.3541` n `107` status `ready` deltaP `0.9378` edge `-0.5161` maxDD `-0.2397`
- `market_context_high->crypto_alt_4h` score `-7.017` n `116` status `ready` deltaP `-5.2249` edge `-0.0682` maxDD `-52.3937`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

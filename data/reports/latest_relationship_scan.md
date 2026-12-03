# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-03T03:37:33.349624+00:00`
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

- `market_context_high->unknown_4h` score `283.279` n `116` status `ready` deltaP `0.5625` edge `23.6095` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.7599` n `116` status `ready` deltaP `31.4955` edge `0.1957` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.4184` n `116` status `ready` deltaP `11.878` edge `0.0028` maxDD `-0.2674`
- `market_context_high->crypto_major_4h` score `0.1024` n `116` status `ready` deltaP `13.2517` edge `0.4019` maxDD `-24.836`
- `market_context_high->equity_24h` score `-0.0082` n `116` status `ready` deltaP `8.2316` edge `-0.0359` maxDD `-0.2397`
- `market_context_high->fx_4h` score `-0.0106` n `116` status `ready` deltaP `10.0557` edge `0.0026` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.077` n `116` status `ready` deltaP `19.7438` edge `0.0382` maxDD `-5.0429`
- `market_context_high->index_24h` score `-0.2623` n `116` status `ready` deltaP `3.8913` edge `0.0049` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.5586` n `116` status `ready` deltaP `-1.7964` edge `-0.0035` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.7077` n `116` status `ready` deltaP `-5.2395` edge `-0.0046` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-1.0208` n `116` status `ready` deltaP `-7.7173` edge `-0.0167` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-1.2832` n `116` status `ready` deltaP `-3.9232` edge `-0.0453` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-1.3456` n `116` status `ready` deltaP `-3.4483` edge `0.0493` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.405` n `116` status `ready` deltaP `-10.0873` edge `0.0217` maxDD `-1.0997`
- `market_context_high->equity_4h` score `-2.0513` n `116` status `ready` deltaP `-3.7216` edge `-0.0345` maxDD `-6.9605`
- `market_context_high->index_4h` score `-2.0542` n `116` status `ready` deltaP `-13.1045` edge `-0.0012` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.6123` n `116` status `ready` deltaP `-8.7343` edge `-0.0212` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.7849` n `116` status `ready` deltaP `-14.2609` edge `-0.0438` maxDD `-2.1226`
- `market_context_high->crypto_major_24h` score `-4.7183` n `116` status `ready` deltaP `4.1427` edge `0.3848` maxDD `-63.3858`
- `market_context_high->metal_24h` score `-5.0543` n `116` status `ready` deltaP `-1.4667` edge `-0.2282` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

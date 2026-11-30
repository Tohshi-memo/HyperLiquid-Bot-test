# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T20:52:29.085645+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8516`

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

- `market_context_high->unknown_4h` score `19.8282` n `92` status `ready` deltaP `1.6371` edge `1.6481` maxDD `-0.2001`
- `market_context_high->equity_24h` score `2.9643` n `80` status `ready` deltaP `13.9931` edge `0.1734` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `2.7777` n `80` status `ready` deltaP `29.8611` edge `0.0324` maxDD `0.0`
- `market_context_high->index_24h` score `0.7347` n `80` status `ready` deltaP `11.3889` edge `0.038` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.3897` n `102` status `ready` deltaP `8.5094` edge `-0.0002` maxDD `-0.2578`
- `market_context_high->fx_24h` score `-0.138` n `80` status `ready` deltaP `9.2708` edge `0.0091` maxDD `-1.7545`
- `market_context_high->index_1h` score `-0.6508` n `102` status `ready` deltaP `-4.356` edge `-0.0032` maxDD `-0.4295`
- `market_context_high->metal_4h` score `-0.6819` n `92` status `ready` deltaP `-2.671` edge `0.004` maxDD `-0.5561`
- `market_context_high->metal_1h` score `-0.7461` n `102` status `ready` deltaP `-4.4529` edge `-0.0056` maxDD `-0.8294`
- `market_context_high->fx_4h` score `-0.9635` n `92` status `ready` deltaP `-0.6893` edge `-0.0089` maxDD `-1.3434`
- `market_context_high->commodity_1h` score `-1.0235` n `102` status `ready` deltaP `-3.7572` edge `-0.0041` maxDD `-1.1581`
- `market_context_high->equity_4h` score `-1.3951` n `92` status `ready` deltaP `-4.6329` edge `0.0557` maxDD `-6.9605`
- `market_context_high->metal_24h` score `-1.4019` n `80` status `ready` deltaP `1.6667` edge `-0.0861` maxDD `-1.3792`
- `market_context_high->commodity_4h` score `-1.5202` n `92` status `ready` deltaP `-14.6076` edge `0.037` maxDD `-1.0946`
- `market_context_high->index_4h` score `-1.8508` n `92` status `ready` deltaP `-10.3327` edge `0.0064` maxDD `-0.984`
- `market_context_high->equity_1h` score `-2.0128` n `102` status `ready` deltaP `-5.7708` edge `-0.0362` maxDD `-3.7783`
- `market_context_high->crypto_major_4h` score `-2.6111` n `92` status `ready` deltaP `3.864` edge `0.1166` maxDD `-24.836`
- `market_context_high->crypto_major_1h` score `-3.8498` n `102` status `ready` deltaP `-11.3831` edge `-0.0461` maxDD `-13.2394`
- `market_context_high->crypto_alt_1h` score `-5.5998` n `102` status `ready` deltaP `-14.8028` edge `-0.1116` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-9.123` n `92` status `ready` deltaP `-13.7527` edge `-0.2786` maxDD `-52.6129`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

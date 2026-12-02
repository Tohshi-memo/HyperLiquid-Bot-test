# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-02T06:52:27.864665+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8282`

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

- `market_context_high->unknown_4h` score `192.9996` n `116` status `ready` deltaP `0.7149` edge `16.0852` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.9234` n `116` status `ready` deltaP `29.7594` edge `0.2209` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.3055` n `116` status `ready` deltaP `9.9319` edge `0.0013` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.1773` n `116` status `ready` deltaP `7.4642` edge `-0.0015` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.3544` n `116` status `ready` deltaP `15.9244` edge `0.0281` maxDD `-5.0429`
- `market_context_high->index_1h` score `-0.64` n `116` status `ready` deltaP `-3.8922` edge `-0.0049` maxDD `-0.4295`
- `market_context_high->commodity_1h` score `-0.7331` n `116` status `ready` deltaP `-4.1916` edge `-0.0099` maxDD `-1.1581`
- `market_context_high->metal_1h` score `-0.9273` n `116` status `ready` deltaP `-6.0706` edge `-0.0157` maxDD `-1.0176`
- `market_context_high->crypto_major_4h` score `-1.1073` n `116` status `ready` deltaP `8.6785` edge `0.2773` maxDD `-24.836`
- `market_context_high->index_24h` score `-1.2148` n `116` status `ready` deltaP `-2.7059` edge `-0.0305` maxDD `-0.2158`
- `market_context_high->equity_1h` score `-1.288` n `116` status `ready` deltaP `-3.025` edge `-0.0519` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-1.6403` n `116` status `ready` deltaP `-4.7956` edge `0.0205` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.7538` n `116` status `ready` deltaP `-14.0507` edge `0.0034` maxDD `-1.0997`
- `market_context_high->index_4h` score `-2.0886` n `116` status `ready` deltaP `-13.1045` edge `-0.0056` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.4578` n `116` status `ready` deltaP `-3.874` edge `-0.0856` maxDD `-6.9605`
- `market_context_high->metal_4h` score `-2.5741` n `116` status `ready` deltaP `-11.8219` edge `-0.0425` maxDD `-2.1226`
- `market_context_high->crypto_alt_1h` score `-2.7341` n `116` status `ready` deltaP `-8.1355` edge `-0.0408` maxDD `-16.7721`
- `market_context_high->metal_24h` score `-5.4152` n `116` status `ready` deltaP `-4.4181` edge `-0.2386` maxDD `-7.6573`
- `market_context_high->equity_24h` score `-5.5429` n `116` status `ready` deltaP `0.5927` edge `-0.4462` maxDD `-0.2397`
- `market_context_high->crypto_alt_4h` score `-6.6925` n `116` status `ready` deltaP `-4.1579` edge `-0.0337` maxDD `-52.3937`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

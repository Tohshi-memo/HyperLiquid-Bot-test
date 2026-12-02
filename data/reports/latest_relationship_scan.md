# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-02T20:22:38.023016+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8080`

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

- `market_context_high->unknown_4h` score `309.4262` n `116` status `ready` deltaP `0.8674` edge `25.7864` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.6501` n `116` status `ready` deltaP `30.4538` edge `0.1935` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.399` n `116` status `ready` deltaP `11.5786` edge `0.0023` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.0184` n `116` status `ready` deltaP `10.0557` edge `0.0016` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.2259` n `116` status `ready` deltaP `17.6605` edge `0.033` maxDD `-5.0429`
- `market_context_high->crypto_major_4h` score `-0.4217` n `116` status `ready` deltaP `10.5078` edge `0.353` maxDD `-24.836`
- `market_context_high->equity_24h` score `-0.5342` n `116` status `ready` deltaP `6.3219` edge `-0.067` maxDD `-0.2397`
- `market_context_high->index_24h` score `-0.5433` n `116` status `ready` deltaP `1.1135` edge `0.0` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.6412` n `116` status `ready` deltaP `-3.1437` edge `-0.0051` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.7101` n `116` status `ready` deltaP `-5.2395` edge `-0.0049` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-1.0146` n `116` status `ready` deltaP `-7.5676` edge `-0.0169` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-1.3931` n `116` status `ready` deltaP `-4.6717` edge `-0.0544` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-1.4683` n `116` status `ready` deltaP `-11.1544` edge `0.0207` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.5109` n `116` status `ready` deltaP `-4.3465` edge `0.0341` maxDD `-13.2394`
- `market_context_high->index_4h` score `-2.1404` n `116` status `ready` deltaP `-14.4764` edge `-0.0031` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.3543` n `116` status `ready` deltaP `-5.0935` edge `-0.0642` maxDD `-6.9605`
- `market_context_high->crypto_alt_1h` score `-2.7098` n `116` status `ready` deltaP `-9.0337` edge `-0.0317` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.889` n `116` status `ready` deltaP `-15.0231` edge `-0.0474` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.5004` n `116` status `ready` deltaP `-0.0778` edge `-0.1913` maxDD `-7.6573`
- `market_context_high->crypto_major_24h` score `-5.8244` n `116` status `ready` deltaP `-0.7184` edge `0.2754` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

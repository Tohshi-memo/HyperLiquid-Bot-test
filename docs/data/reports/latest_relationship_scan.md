# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T00:07:32.397831+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `6116`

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

- `market_context_high->unknown_4h` score `294.4215` n `114` status `ready` deltaP `1.9041` edge `24.5291` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `7.165` n `114` status `ready` deltaP `16.7124` edge `1.7906` maxDD `-61.3412`
- `market_context_high->equity_24h` score `7.0981` n `114` status `ready` deltaP `15.5337` edge `0.5076` maxDD `-0.2384`
- `market_context_high->commodity_24h` score `5.4821` n `114` status `ready` deltaP `40.1681` edge `0.2814` maxDD `-3.3879`
- `market_context_high->crypto_major_4h` score `3.0207` n `114` status `ready` deltaP `17.9531` edge `0.7447` maxDD `-24.836`
- `market_context_high->index_24h` score `1.6667` n `114` status `ready` deltaP `16.0545` edge `0.0759` maxDD `-0.1894`
- `market_context_high->fx_1h` score `0.4064` n `114` status `ready` deltaP `11.7659` edge `0.002` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.2003` n `114` status `ready` deltaP `6.6324` edge `0.0011` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.2023` n `114` status `ready` deltaP `16.2098` edge `0.0457` maxDD `-5.0429`
- `market_context_high->crypto_major_1h` score `-0.2399` n `114` status `ready` deltaP `2.3505` edge `0.1524` maxDD `-13.2394`
- `market_context_high->commodity_1h` score `-0.3472` n `114` status `ready` deltaP `3.7215` edge `0.0024` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.5605` n `114` status `ready` deltaP `-3.1437` edge `0.0003` maxDD `-0.4295`
- `market_context_high->commodity_4h` score `-0.7587` n `114` status `ready` deltaP `-0.7328` edge `0.0422` maxDD `-1.0997`
- `market_context_high->equity_4h` score `-0.7921` n `114` status `ready` deltaP `-0.2246` edge `0.1031` maxDD `-6.9193`
- `market_context_high->equity_1h` score `-0.8079` n `114` status `ready` deltaP `-1.1529` edge `-0.0031` maxDD `-3.7569`
- `market_context_high->metal_1h` score `-0.895` n `114` status `ready` deltaP `-5.883` edge `-0.0128` maxDD `-1.0176`
- `market_context_high->crypto_alt_1h` score `-1.4341` n `114` status `ready` deltaP `-1.8857` edge `0.0842` maxDD `-16.7721`
- `market_context_high->index_4h` score `-1.7808` n `114` status `ready` deltaP `-10.2161` edge `0.0146` maxDD `-0.984`
- `market_context_high->metal_4h` score `-2.7701` n `114` status `ready` deltaP `-15.0219` edge `-0.0375` maxDD `-2.1226`
- `market_context_high->crypto_alt_4h` score `-3.0091` n `114` status `ready` deltaP `5.9424` edge `0.355` maxDD `-51.0988`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-28T00:22:28.277367+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12342`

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

- `news_risk_high->unknown_24h` score `806.8704` n `74` status `ready` deltaP `2.4306` edge `67.223` maxDD `0.0`
- `risk_on_high->unknown_4h` score `359.0618` n `37` status `ready` deltaP `11.4329` edge `29.8456` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `359.0618` n `37` status `ready` deltaP `11.4329` edge `29.8456` maxDD `0.0`
- `market_context_high->unknown_24h` score `211.7916` n `83` status `ready` deltaP `1.2258` edge `17.6455` maxDD `-0.0166`
- `market_context_high->unknown_4h` score `131.3301` n `163` status `ready` deltaP `5.9114` edge `10.9137` maxDD `-0.3812`
- `market_context_high->equity_24h` score `5.5949` n `83` status `ready` deltaP `29.1186` edge `0.5139` maxDD `-17.009`
- `risk_on_high->unknown_1h` score `4.0883` n `49` status `ready` deltaP `3.5287` edge `0.34` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `4.0883` n `49` status `ready` deltaP `3.5287` edge `0.34` maxDD `-1.1601`
- `news_risk_high->unknown_1h` score `3.3386` n `74` status `ready` deltaP `-3.8072` edge `0.3312` maxDD `-1.2083`
- `market_context_high->crypto_major_24h` score `3.1849` n `83` status `ready` deltaP `13.0564` edge `0.2558` maxDD `-3.8615`
- `market_context_high->index_24h` score `2.7598` n `83` status `ready` deltaP `34.3792` edge `0.0413` maxDD `-1.2412`
- `market_context_high->crypto_alt_24h` score `2.3303` n `83` status `ready` deltaP `11.3726` edge `0.3296` maxDD `-11.5647`
- `market_context_high->metal_24h` score `1.4854` n `83` status `ready` deltaP `16.3027` edge `0.0891` maxDD `-2.587`
- `news_risk_high->metal_4h` score `1.0514` n `74` status `ready` deltaP `19.1002` edge `0.0035` maxDD `-0.4576`
- `market_context_high->equity_4h` score `0.8778` n `163` status `ready` deltaP `12.4728` edge `0.0983` maxDD `-5.9976`
- `news_risk_high->metal_24h` score `0.8483` n `74` status `ready` deltaP `22.2128` edge `-0.0363` maxDD `-0.2877`
- `news_risk_high->fx_4h` score `0.6869` n `74` status `ready` deltaP `16.826` edge `0.003` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6593` n `74` status `ready` deltaP `11.8587` edge `0.0017` maxDD `-0.0655`
- `market_context_high->index_4h` score `0.4703` n `163` status `ready` deltaP `11.0635` edge `0.0121` maxDD `-0.7333`
- `market_context_high->metal_4h` score `0.2339` n `163` status `ready` deltaP `13.2388` edge `0.0104` maxDD `-2.3332`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

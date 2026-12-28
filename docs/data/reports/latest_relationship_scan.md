# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-28T08:52:28.309918+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11686`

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

- `news_risk_high->unknown_24h` score `647.6483` n `74` status `ready` deltaP `2.0833` edge `53.9568` maxDD `0.0`
- `market_context_high->unknown_24h` score `599.477` n `117` status `ready` deltaP `1.2286` edge `49.9526` maxDD `-0.0166`
- `risk_on_high->unknown_4h` score `142.9223` n `58` status `ready` deltaP `10.2134` edge `11.8421` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `142.9223` n `58` status `ready` deltaP `10.2134` edge `11.8421` maxDD `0.0`
- `market_context_high->unknown_4h` score `61.1028` n `197` status `ready` deltaP `5.6449` edge `5.0632` maxDD `-0.3812`
- `news_risk_high->metal_4h` score `1.012` n `74` status `ready` deltaP `18.338` edge `0.0053` maxDD `-0.4576`
- `news_risk_high->unknown_1h` score `0.9411` n `74` status `ready` deltaP `-4.7054` edge `0.1374` maxDD `-1.2083`
- `news_risk_high->metal_24h` score `0.7168` n `74` status `ready` deltaP `22.0392` edge `-0.0461` maxDD `-0.2877`
- `news_risk_high->fx_4h` score `0.496` n `74` status `ready` deltaP `14.8442` edge `0.0003` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.4545` n `74` status `ready` deltaP `9.4635` edge `0.0006` maxDD `-0.0655`
- `news_risk_high->metal_1h` score `0.1415` n `74` status `ready` deltaP `6.3198` edge `-0.0004` maxDD `-0.221`
- `risk_on_high->fx_4h` score `0.0475` n `58` status `ready` deltaP `8.9728` edge `-0.0003` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.0475` n `58` status `ready` deltaP `8.9728` edge `-0.0003` maxDD `-0.2748`
- `market_context_high->index_1h` score `-0.2149` n `209` status `ready` deltaP `6.9084` edge `-0.0003` maxDD `-0.8642`
- `news_risk_high->crypto_alt_1h` score `-0.236` n `74` status `ready` deltaP `5.4014` edge `0.0323` maxDD `-3.8849`
- `risk_on_high->fx_1h` score `-0.2566` n `58` status `ready` deltaP `2.101` edge `0.0005` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.2566` n `58` status `ready` deltaP `2.101` edge `0.0005` maxDD `-0.1253`
- `news_risk_high->index_1h` score `-0.3309` n `74` status `ready` deltaP `-2.2536` edge `-0.0002` maxDD `-0.1763`
- `market_context_high->fx_1h` score `-0.3431` n `209` status `ready` deltaP `3.1982` edge `-0.0009` maxDD `-0.486`
- `news_risk_high->commodity_24h` score `-0.4265` n `74` status `ready` deltaP `9.8113` edge `0.1082` maxDD `-3.596`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

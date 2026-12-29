# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-29T02:07:43.402182+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12649`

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

- `news_risk_high->unknown_24h` score `488.6372` n `74` status `ready` deltaP `0.8651` edge `40.714` maxDD `0.0`
- `market_context_high->unknown_24h` score `488.1788` n `180` status `ready` deltaP `0.8651` edge `40.6758` maxDD `0.0`
- `risk_on_high->unknown_24h` score `397.6424` n `58` status `ready` deltaP `0.8651` edge `33.1311` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `397.6424` n `58` status `ready` deltaP `0.8651` edge `33.1311` maxDD `0.0`
- `market_context_high->unknown_4h` score `132.469` n `233` status `ready` deltaP `6.0177` edge `11.0079` maxDD `-0.3812`
- `risk_on_high->unknown_4h` score `98.0029` n `58` status `ready` deltaP `9.4512` edge `8.1039` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `98.0029` n `58` status `ready` deltaP `9.4512` edge `8.1039` maxDD `0.0`
- `news_risk_high->unknown_1h` score `10.0313` n `74` status `ready` deltaP `-6.0527` edge `0.9039` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `3.0245` n `58` status `ready` deltaP `34.1248` edge `0.0457` maxDD `-0.3591`
- `risk_on_and_context->fx_24h` score `3.0245` n `58` status `ready` deltaP `34.1248` edge `0.0457` maxDD `-0.3591`
- `news_risk_high->commodity_24h` score `1.4735` n `74` status `ready` deltaP `21.5094` edge `0.2738` maxDD `-3.596`
- `news_risk_high->metal_24h` score `0.8345` n `74` status `ready` deltaP `21.9208` edge `-0.0355` maxDD `-0.2877`
- `news_risk_high->metal_4h` score `0.8022` n `74` status `ready` deltaP `16.6611` edge `-0.001` maxDD `-0.4576`
- `news_risk_high->fx_1h` score `0.6293` n `74` status `ready` deltaP `11.5593` edge `0.0012` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.6043` n `74` status `ready` deltaP `16.0638` edge `0.0012` maxDD `-0.3012`
- `market_context_high->fx_24h` score `0.5474` n `180` status `ready` deltaP `18.416` edge `0.0276` maxDD `-1.0474`
- `risk_on_high->fx_4h` score `0.1179` n `58` status `ready` deltaP `10.1924` edge `0.0006` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.1179` n `58` status `ready` deltaP `10.1924` edge `0.0006` maxDD `-0.2748`
- `news_risk_high->metal_1h` score `0.0799` n `74` status `ready` deltaP `5.4216` edge `-0.0023` maxDD `-0.221`
- `risk_on_high->fx_1h` score `-0.1429` n `58` status `ready` deltaP `4.1968` edge `0.0011` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

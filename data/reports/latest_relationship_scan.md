# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-28T04:07:49.594639+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12070`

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

- `news_risk_high->unknown_24h` score `753.6912` n `74` status `ready` deltaP `2.4306` edge `62.7914` maxDD `0.0`
- `market_context_high->unknown_24h` score `346.5099` n `98` status `ready` deltaP `1.4102` edge `28.8708` maxDD `-0.0166`
- `risk_on_high->unknown_4h` score `194.7672` n `52` status `ready` deltaP `11.2805` edge `16.1554` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `194.7672` n `52` status `ready` deltaP `11.2805` edge `16.1554` maxDD `0.0`
- `market_context_high->unknown_4h` score `100.4` n `178` status `ready` deltaP `6.2243` edge `8.3341` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `3.0074` n `74` status `ready` deltaP `-4.1066` edge `0.3056` maxDD `-1.2083`
- `market_context_high->equity_24h` score `2.1361` n `98` status `ready` deltaP `17.5879` edge `0.3567` maxDD `-17.009`
- `news_risk_high->metal_4h` score `1.1104` n `74` status `ready` deltaP `19.2526` edge `0.0074` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.79` n `74` status `ready` deltaP `22.0392` edge `-0.04` maxDD `-0.2877`
- `market_context_high->index_24h` score `0.685` n `98` status `ready` deltaP `23.7705` edge `0.0282` maxDD `-1.2412`
- `news_risk_high->fx_1h` score `0.5946` n `74` status `ready` deltaP `11.1102` edge `0.0013` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.5032` n `74` status `ready` deltaP `14.8442` edge `0.0009` maxDD `-0.3012`
- `risk_on_high->fx_4h` score `0.4454` n `52` status `ready` deltaP `15.9357` edge `0.0043` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.4454` n `52` status `ready` deltaP `15.9357` edge `0.0043` maxDD `-0.2748`
- `news_risk_high->metal_1h` score `0.1726` n `74` status `ready` deltaP `6.7689` edge `0.0006` maxDD `-0.221`
- `market_context_high->index_1h` score `-0.1141` n `190` status `ready` deltaP `8.4983` edge `0.0003` maxDD `-0.7271`
- `risk_on_high->fx_1h` score `-0.1655` n `58` status `ready` deltaP `3.7477` edge `0.0012` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.1655` n `58` status `ready` deltaP `3.7477` edge `0.0012` maxDD `-0.1253`
- `news_risk_high->crypto_alt_1h` score `-0.2695` n `74` status `ready` deltaP `5.2517` edge `0.029` maxDD `-3.8849`
- `market_context_high->metal_24h` score `-0.3688` n `98` status `ready` deltaP `4.6096` edge `0.0239` maxDD `-4.1534`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

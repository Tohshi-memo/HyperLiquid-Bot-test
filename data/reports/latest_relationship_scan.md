# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-28T16:22:32.525883+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12380`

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

- `market_context_high->unknown_24h` score `575.6523` n `147` status `ready` deltaP `0.3596` edge `47.973` maxDD `-0.0166`
- `news_risk_high->unknown_24h` score `562.2148` n `74` status `ready` deltaP `1.0399` edge `46.8443` maxDD `0.0`
- `risk_on_high->unknown_4h` score `98.8625` n `58` status `ready` deltaP `8.8415` edge `8.1796` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `98.8625` n `58` status `ready` deltaP `8.8415` edge `8.1796` maxDD `0.0`
- `market_context_high->unknown_4h` score `90.3716` n `226` status `ready` deltaP `4.8592` edge `7.5075` maxDD `-0.3812`
- `news_risk_high->metal_4h` score `0.9672` n `74` status `ready` deltaP `18.0331` edge `0.0036` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.7355` n `74` status `ready` deltaP `22.1532` edge `-0.0453` maxDD `-0.2877`
- `news_risk_high->fx_1h` score `0.5922` n `74` status `ready` deltaP `11.1102` edge `0.0011` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.5046` n `74` status `ready` deltaP `14.9967` edge `0.0` maxDD `-0.3012`
- `news_risk_high->commodity_24h` score `0.3696` n `74` status `ready` deltaP `14.8906` edge `0.1764` maxDD `-3.596`
- `market_context_high->fx_24h` score `0.2241` n `147` status `ready` deltaP `14.7951` edge `0.0248` maxDD `-1.0474`
- `news_risk_high->metal_1h` score `0.129` n `74` status `ready` deltaP `6.1701` edge `-0.001` maxDD `-0.221`
- `risk_on_high->fx_4h` score `0.053` n `58` status `ready` deltaP `9.1253` edge `-0.0006` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.053` n `58` status `ready` deltaP `9.1253` edge `-0.0006` maxDD `-0.2748`
- `risk_on_high->fx_1h` score `-0.167` n `58` status `ready` deltaP `3.7477` edge `0.001` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.167` n `58` status `ready` deltaP `3.7477` edge `0.001` maxDD `-0.1253`
- `market_context_high->index_1h` score `-0.2119` n `238` status `ready` deltaP `6.9353` edge `-0.0001` maxDD `-0.8642`
- `market_context_high->fx_1h` score `-0.3846` n `238` status `ready` deltaP `2.4002` edge `-0.0009` maxDD `-0.486`
- `news_risk_high->index_1h` score `-0.4166` n `74` status `ready` deltaP `-3.7506` edge `-0.0012` maxDD `-0.1763`
- `news_risk_high->crypto_alt_1h` score `-0.437` n `74` status `ready` deltaP `3.1559` edge `0.0215` maxDD `-3.8849`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

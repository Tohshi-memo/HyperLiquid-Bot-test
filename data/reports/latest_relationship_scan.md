# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-28T03:52:32.881358+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12100`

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

- `news_risk_high->unknown_24h` score `756.9552` n `74` status `ready` deltaP `2.4306` edge `63.0634` maxDD `0.0`
- `market_context_high->unknown_24h` score `340.7647` n `97` status `ready` deltaP `1.3997` edge `28.3921` maxDD `-0.0166`
- `risk_on_high->unknown_4h` score `205.5144` n `51` status `ready` deltaP `11.2805` edge `17.051` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `205.5144` n `51` status `ready` deltaP `11.2805` edge `17.051` maxDD `0.0`
- `market_context_high->unknown_4h` score `102.9117` n `177` status `ready` deltaP `6.1958` edge `8.5436` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `3.095` n `74` status `ready` deltaP `-3.9569` edge `0.3119` maxDD `-1.2083`
- `market_context_high->equity_24h` score `2.385` n `97` status `ready` deltaP `18.3348` edge `0.3683` maxDD `-17.009`
- `news_risk_high->metal_4h` score `1.0958` n `74` status `ready` deltaP `19.1002` edge `0.0072` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.7876` n `74` status `ready` deltaP `22.0392` edge `-0.0402` maxDD `-0.2877`
- `market_context_high->index_24h` score `0.7591` n `97` status `ready` deltaP `24.4648` edge `0.0289` maxDD `-1.2412`
- `news_risk_high->fx_1h` score `0.5946` n `74` status `ready` deltaP `11.1102` edge `0.0013` maxDD `-0.0655`
- `risk_on_high->fx_4h` score `0.5195` n `51` status `ready` deltaP `17.2555` edge `0.005` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.5195` n `51` status `ready` deltaP `17.2555` edge `0.005` maxDD `-0.2748`
- `news_risk_high->fx_4h` score `0.5032` n `74` status `ready` deltaP `14.8442` edge `0.0009` maxDD `-0.3012`
- `news_risk_high->metal_1h` score `0.1641` n `74` status `ready` deltaP `6.6192` edge `0.0005` maxDD `-0.221`
- `market_context_high->index_1h` score `-0.1254` n `189` status `ready` deltaP `8.2811` edge `0.0003` maxDD `-0.7271`
- `risk_on_high->fx_1h` score `-0.1655` n `58` status `ready` deltaP `3.7477` edge `0.0012` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.1655` n `58` status `ready` deltaP `3.7477` edge `0.0012` maxDD `-0.1253`
- `market_context_high->metal_24h` score `-0.2266` n `97` status `ready` deltaP `5.3354` edge `0.0285` maxDD `-3.7827`
- `news_risk_high->crypto_alt_1h` score `-0.271` n `74` status `ready` deltaP `5.2517` edge `0.0288` maxDD `-3.8849`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

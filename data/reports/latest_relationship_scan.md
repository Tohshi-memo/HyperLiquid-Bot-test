# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-29T06:37:43.216727+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12517`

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

- `market_context_high->unknown_24h` score `473.8531` n `198` status `ready` deltaP `0.8636` edge `39.482` maxDD `0.0`
- `news_risk_high->unknown_24h` score `433.6039` n `74` status `ready` deltaP `0.8636` edge `36.1279` maxDD `0.0`
- `risk_on_high->unknown_24h` score `342.6091` n `58` status `ready` deltaP `0.8636` edge `28.545` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `342.6091` n `58` status `ready` deltaP `0.8636` edge `28.545` maxDD `0.0`
- `market_context_high->unknown_4h` score `133.0328` n `233` status `ready` deltaP `6.7644` edge `11.0499` maxDD `-0.3812`
- `risk_on_high->unknown_4h` score `98.5666` n `58` status `ready` deltaP `10.1979` edge `8.1459` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `98.5666` n `58` status `ready` deltaP `10.1979` edge `8.1459` maxDD `0.0`
- `news_risk_high->unknown_1h` score `9.8705` n `74` status `ready` deltaP `-5.903` edge `0.8895` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `3.0878` n `58` status `ready` deltaP `34.7358` edge `0.0469` maxDD `-0.3591`
- `risk_on_and_context->fx_24h` score `3.0878` n `58` status `ready` deltaP `34.7358` edge `0.0469` maxDD `-0.3591`
- `news_risk_high->commodity_24h` score `1.8354` n `74` status `ready` deltaP `24.4783` edge `0.3004` maxDD `-3.596`
- `news_risk_high->fx_4h` score `0.8061` n `74` status `ready` deltaP `18.271` edge `0.0033` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6461` n `74` status `ready` deltaP `11.709` edge `0.0016` maxDD `-0.0655`
- `news_risk_high->metal_4h` score `0.4788` n `74` status `ready` deltaP `14.0133` edge `-0.0103` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.4569` n `74` status `ready` deltaP `18.9259` edge `-0.047` maxDD `-0.2877`
- `market_context_high->fx_24h` score `0.3866` n `198` status `ready` deltaP `17.0068` edge `0.0236` maxDD `-1.0474`
- `risk_on_high->fx_4h` score `0.249` n `58` status `ready` deltaP `12.3996` edge `0.0027` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.249` n `58` status `ready` deltaP `12.3996` edge `0.0027` maxDD `-0.2748`
- `news_risk_high->metal_1h` score `0.0246` n `74` status `ready` deltaP `4.6731` edge `-0.0044` maxDD `-0.221`
- `risk_on_high->fx_1h` score `-0.132` n `58` status `ready` deltaP `4.3465` edge `0.0015` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T22:22:39.661931+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12459`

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

- `news_risk_high->unknown_24h` score `835.5573` n `74` status `ready` deltaP `2.9514` edge `69.6101` maxDD `0.0`
- `market_context_high->unknown_4h` score `142.4354` n `158` status `ready` deltaP `5.7367` edge `11.8403` maxDD `-0.3812`
- `market_context_high->unknown_24h` score `80.7726` n `78` status `ready` deltaP `-0.8948` edge `6.752` maxDD `-0.5323`
- `news_risk_high->unknown_1h` score `6.7358` n `74` status `ready` deltaP `-3.8072` edge `0.6143` maxDD `-1.2083`
- `market_context_high->equity_24h` score `6.3686` n `78` status `ready` deltaP `33.7339` edge `0.5476` maxDD `-17.009`
- `market_context_high->crypto_alt_24h` score `3.318` n `78` status `ready` deltaP `15.8521` edge `0.4089` maxDD `-16.0462`
- `market_context_high->index_24h` score `3.1341` n `78` status `ready` deltaP `38.6085` edge `0.0443` maxDD `-1.2412`
- `market_context_high->crypto_major_24h` score `2.9599` n `78` status `ready` deltaP `16.8136` edge `0.2941` maxDD `-9.7624`
- `market_context_high->metal_24h` score `1.5144` n `78` status `ready` deltaP `18.2291` edge `0.0987` maxDD `-3.1889`
- `market_context_high->equity_4h` score `1.095` n `158` status `ready` deltaP `13.9433` edge `0.1066` maxDD `-5.9976`
- `news_risk_high->metal_4h` score `0.9556` n `74` status `ready` deltaP `18.338` edge `0.0006` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.9247` n `74` status `ready` deltaP `22.7336` edge `-0.0334` maxDD `-0.2877`
- `market_context_high->metal_4h` score `0.8406` n `158` status `ready` deltaP `16.6275` edge `0.0217` maxDD `-2.3332`
- `news_risk_high->fx_4h` score `0.7563` n `74` status `ready` deltaP `17.5882` edge `0.0037` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6605` n `74` status `ready` deltaP `11.8587` edge `0.0018` maxDD `-0.0655`
- `market_context_high->index_4h` score `0.5424` n `158` status `ready` deltaP `11.8594` edge `0.0128` maxDD `-0.7333`
- `market_context_high->metal_1h` score `0.3362` n `170` status `ready` deltaP `12.5467` edge `0.0064` maxDD `-0.9622`
- `market_context_high->index_1h` score `0.0729` n `170` status `ready` deltaP `11.305` edge `0.0023` maxDD `-0.7271`
- `news_risk_high->metal_1h` score `0.0612` n `74` status `ready` deltaP `5.1222` edge `-0.0027` maxDD `-0.221`
- `risk_on_high->fx_1h` score `-0.1173` n `41` status `ready` deltaP `4.7064` edge `0.0008` maxDD `-0.1104`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

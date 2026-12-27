# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T22:52:48.421361+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12309`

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

- `news_risk_high->unknown_24h` score `828.383` n `74` status `ready` deltaP `2.7778` edge `69.0134` maxDD `0.0`
- `risk_on_high->unknown_4h` score `485.567` n `31` status `ready` deltaP `11.4329` edge `40.3877` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `485.567` n `31` status `ready` deltaP `11.4329` edge `40.3877` maxDD `0.0`
- `market_context_high->unknown_4h` score `142.7774` n `158` status `ready` deltaP `5.7367` edge `11.8688` maxDD `-0.3812`
- `market_context_high->unknown_24h` score `126.6551` n `78` status `ready` deltaP `0.2137` edge `10.5616` maxDD `-0.3413`
- `risk_on_high->unknown_1h` score `24.2641` n `43` status `ready` deltaP `3.8609` edge `2.0191` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `24.2641` n `43` status `ready` deltaP `3.8609` edge `2.0191` maxDD `-1.1601`
- `market_context_high->equity_24h` score `6.3962` n `78` status `ready` deltaP `33.7339` edge `0.5499` maxDD `-17.009`
- `market_context_high->crypto_alt_24h` score `4.6919` n `78` status `ready` deltaP `15.8521` edge `0.4556` maxDD `-10.2895`
- `market_context_high->crypto_major_24h` score `4.6219` n `78` status `ready` deltaP `17.922` edge `0.3527` maxDD `-4.6283`
- `news_risk_high->unknown_1h` score `3.4358` n `74` status `ready` deltaP `-3.8072` edge `0.3393` maxDD `-1.2083`
- `market_context_high->index_24h` score `3.1353` n `78` status `ready` deltaP `38.6085` edge `0.0444` maxDD `-1.2412`
- `market_context_high->metal_24h` score `1.9198` n `78` status `ready` deltaP `20.446` edge `0.1043` maxDD `-2.7831`
- `market_context_high->equity_4h` score `1.1419` n `158` status `ready` deltaP `14.4238` edge `0.1073` maxDD `-5.9976`
- `news_risk_high->metal_4h` score `0.9896` n `74` status `ready` deltaP `18.6429` edge `0.0014` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.885` n `74` status `ready` deltaP `22.3864` edge `-0.0344` maxDD `-0.2877`
- `market_context_high->metal_4h` score `0.7337` n `158` status `ready` deltaP `15.6665` edge `0.0192` maxDD `-2.3332`
- `news_risk_high->fx_4h` score `0.7295` n `74` status `ready` deltaP `17.2833` edge `0.0035` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6593` n `74` status `ready` deltaP `11.8587` edge `0.0017` maxDD `-0.0655`
- `market_context_high->index_4h` score `0.6264` n `158` status `ready` deltaP `12.8203` edge `0.0134` maxDD `-0.7333`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

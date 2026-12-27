# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T23:07:27.616576+00:00`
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

- `news_risk_high->unknown_24h` score `824.7691` n `74` status `ready` deltaP `2.6042` edge `68.7134` maxDD `0.0`
- `risk_on_high->unknown_4h` score `460.3394` n `32` status `ready` deltaP `11.4329` edge `38.2854` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `460.3394` n `32` status `ready` deltaP `11.4329` edge `38.2854` maxDD `0.0`
- `market_context_high->unknown_24h` score `149.7785` n `78` status `ready` deltaP `1.3221` edge `12.4771` maxDD `-0.0166`
- `market_context_high->unknown_4h` score `143.0042` n `158` status `ready` deltaP `5.7367` edge `11.8877` maxDD `-0.3812`
- `risk_on_high->unknown_1h` score `20.411` n `44` status `ready` deltaP `4.0283` edge `1.6969` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `20.411` n `44` status `ready` deltaP `4.0283` edge `1.6969` maxDD `-1.1601`
- `market_context_high->equity_24h` score `6.3866` n `78` status `ready` deltaP `33.7339` edge `0.5491` maxDD `-17.009`
- `market_context_high->crypto_major_24h` score `5.3617` n `78` status `ready` deltaP `17.922` edge `0.3783` maxDD `-2.0777`
- `market_context_high->crypto_alt_24h` score `5.3011` n `78` status `ready` deltaP `15.8521` edge `0.4754` maxDD `-7.479`
- `news_risk_high->unknown_1h` score `3.4034` n `74` status `ready` deltaP `-3.9569` edge `0.3376` maxDD `-1.2083`
- `market_context_high->index_24h` score `3.1317` n `78` status `ready` deltaP `38.6085` edge `0.0441` maxDD `-1.2412`
- `market_context_high->metal_24h` score `2.1203` n `78` status `ready` deltaP `21.5545` edge `0.107` maxDD `-2.587`
- `market_context_high->equity_4h` score `1.0794` n `158` status `ready` deltaP `13.9433` edge `0.1053` maxDD `-5.9976`
- `news_risk_high->metal_4h` score `1.0066` n `74` status `ready` deltaP `18.7953` edge `0.0018` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.8675` n `74` status `ready` deltaP `22.2128` edge `-0.0347` maxDD `-0.2877`
- `news_risk_high->fx_4h` score `0.7161` n `74` status `ready` deltaP `17.1308` edge `0.0034` maxDD `-0.3012`
- `market_context_high->metal_4h` score `0.6809` n `158` status `ready` deltaP `15.186` edge `0.018` maxDD `-2.3332`
- `news_risk_high->fx_1h` score `0.6473` n `74` status `ready` deltaP `11.709` edge `0.0017` maxDD `-0.0655`
- `market_context_high->index_4h` score `0.588` n `158` status `ready` deltaP `12.3398` edge `0.0134` maxDD `-0.7333`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-28T06:22:33.198304+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11995`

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

- `news_risk_high->unknown_24h` score `700.0368` n `74` status `ready` deltaP `2.4306` edge `58.3202` maxDD `0.0`
- `market_context_high->unknown_24h` score `497.5476` n `107` status `ready` deltaP `1.496` edge `41.4567` maxDD `-0.0166`
- `risk_on_high->unknown_4h` score `139.8041` n `58` status `ready` deltaP `10.6707` edge `11.5792` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `139.8041` n `58` status `ready` deltaP `10.6707` edge `11.5792` maxDD `0.0`
- `market_context_high->unknown_4h` score `79.2687` n `187` status `ready` deltaP `5.8579` edge `6.5756` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `2.7111` n `74` status `ready` deltaP `-4.2563` edge `0.2819` maxDD `-1.2083`
- `news_risk_high->metal_4h` score `1.0582` n `74` status `ready` deltaP `18.7953` edge `0.0061` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.7444` n `74` status `ready` deltaP `22.0392` edge `-0.0438` maxDD `-0.2877`
- `news_risk_high->fx_1h` score `0.5563` n `74` status `ready` deltaP `10.6611` edge `0.0011` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.5142` n `74` status `ready` deltaP `14.9967` edge `0.0008` maxDD `-0.3012`
- `news_risk_high->metal_1h` score `0.1586` n `74` status `ready` deltaP `6.6192` edge `-0.0002` maxDD `-0.221`
- `risk_on_high->fx_4h` score `0.0593` n `58` status `ready` deltaP `9.1253` edge `0.0002` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.0593` n `58` status `ready` deltaP `9.1253` edge `0.0002` maxDD `-0.2748`
- `market_context_high->index_24h` score `-0.0777` n `107` status `ready` deltaP `18.1058` edge `0.0174` maxDD `-2.1785`
- `market_context_high->index_1h` score `-0.1901` n `199` status `ready` deltaP `7.0833` edge `0.0` maxDD `-0.7271`
- `risk_on_high->fx_1h` score `-0.1904` n `58` status `ready` deltaP `3.2986` edge `0.001` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.1904` n `58` status `ready` deltaP `3.2986` edge `0.001` maxDD `-0.1253`
- `news_risk_high->crypto_alt_1h` score `-0.2399` n `74` status `ready` deltaP `5.5511` edge `0.0308` maxDD `-3.8849`
- `news_risk_high->index_1h` score `-0.3395` n `74` status `ready` deltaP `-2.4033` edge `-0.0003` maxDD `-0.1763`
- `market_context_high->fx_1h` score `-0.4043` n `199` status `ready` deltaP `2.1116` edge `-0.0015` maxDD `-0.486`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

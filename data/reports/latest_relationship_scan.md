# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-29T01:52:54.882667+00:00`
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

- `market_context_high->unknown_24h` score `495.6956` n `179` status `ready` deltaP `0.8651` edge `41.3022` maxDD `0.0`
- `news_risk_high->unknown_24h` score `488.6528` n `74` status `ready` deltaP `0.8651` edge `40.7153` maxDD `0.0`
- `risk_on_high->unknown_24h` score `397.658` n `58` status `ready` deltaP `0.8651` edge `33.1324` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `397.658` n `58` status `ready` deltaP `0.8651` edge `33.1324` maxDD `0.0`
- `market_context_high->unknown_4h` score `132.4328` n `233` status `ready` deltaP `5.8653` edge `11.0059` maxDD `-0.3812`
- `risk_on_high->unknown_4h` score `97.9667` n `58` status `ready` deltaP `9.2988` edge `8.1019` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `97.9667` n `58` status `ready` deltaP `9.2988` edge `8.1019` maxDD `0.0`
- `news_risk_high->unknown_1h` score `9.9929` n `74` status `ready` deltaP `-6.0527` edge `0.9007` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `3.0095` n `58` status `ready` deltaP `33.9518` edge `0.0456` maxDD `-0.3591`
- `risk_on_and_context->fx_24h` score `3.0095` n `58` status `ready` deltaP `33.9518` edge `0.0456` maxDD `-0.3591`
- `news_risk_high->commodity_24h` score `1.4528` n `74` status `ready` deltaP `21.3363` edge `0.2723` maxDD `-3.596`
- `news_risk_high->metal_24h` score `0.8369` n `74` status `ready` deltaP `21.9208` edge `-0.0353` maxDD `-0.2877`
- `news_risk_high->metal_4h` score `0.8192` n `74` status `ready` deltaP `16.8136` edge `-0.0006` maxDD `-0.4576`
- `news_risk_high->fx_1h` score `0.6173` n `74` status `ready` deltaP `11.4096` edge `0.0012` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.5909` n `74` status `ready` deltaP `15.9113` edge `0.0011` maxDD `-0.3012`
- `market_context_high->fx_24h` score `0.5682` n `179` status `ready` deltaP `18.6465` edge `0.0278` maxDD `-1.0474`
- `risk_on_high->fx_4h` score `0.1092` n `58` status `ready` deltaP `10.0399` edge `0.0005` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.1092` n `58` status `ready` deltaP `10.0399` edge `0.0005` maxDD `-0.2748`
- `news_risk_high->metal_1h` score `0.069` n `74` status `ready` deltaP `5.2719` edge `-0.0027` maxDD `-0.221`
- `risk_on_high->fx_1h` score `-0.1507` n `58` status `ready` deltaP `4.0471` edge `0.0011` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

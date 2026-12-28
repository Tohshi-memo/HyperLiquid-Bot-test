# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-28T03:07:53.273416+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12133`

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

- `news_risk_high->unknown_24h` score `767.4972` n `74` status `ready` deltaP `2.4306` edge `63.9419` maxDD `0.0`
- `market_context_high->unknown_24h` score `318.4973` n `94` status `ready` deltaP `1.3668` edge `26.5367` maxDD `-0.0166`
- `risk_on_high->unknown_4h` score `240.9998` n `48` status `ready` deltaP `11.4329` edge `20.0071` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `240.9998` n `48` status `ready` deltaP `11.4329` edge `20.0071` maxDD `0.0`
- `market_context_high->unknown_4h` score `110.9581` n `174` status `ready` deltaP `6.2605` edge `9.2137` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `3.1694` n `74` status `ready` deltaP `-3.9569` edge `0.3181` maxDD `-1.2083`
- `market_context_high->equity_24h` score `3.1203` n `94` status `ready` deltaP `20.6708` edge `0.4015` maxDD `-17.009`
- `news_risk_high->metal_4h` score `1.0814` n `74` status `ready` deltaP `19.1002` edge `0.006` maxDD `-0.4576`
- `market_context_high->index_24h` score `0.9898` n `94` status `ready` deltaP `26.6364` edge `0.0315` maxDD `-1.2412`
- `news_risk_high->metal_24h` score `0.784` n `74` status `ready` deltaP `22.0392` edge `-0.0405` maxDD `-0.2877`
- `news_risk_high->fx_1h` score `0.6329` n `74` status `ready` deltaP `11.5593` edge `0.0015` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.5445` n `74` status `ready` deltaP `15.3016` edge `0.0013` maxDD `-0.3012`
- `risk_on_high->fx_4h` score `0.4374` n `48` status `ready` deltaP `15.7521` edge `0.0045` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.4374` n `48` status `ready` deltaP `15.7521` edge `0.0045` maxDD `-0.2748`
- `market_context_high->metal_24h` score `0.2127` n `94` status `ready` deltaP `7.6057` edge `0.0427` maxDD `-2.7212`
- `news_risk_high->metal_1h` score `0.1376` n `74` status `ready` deltaP `6.1701` edge `0.0001` maxDD `-0.221`
- `market_context_high->index_1h` score `-0.1251` n `186` status `ready` deltaP `8.3028` edge `0.0002` maxDD `-0.7271`
- `risk_on_high->fx_1h` score `-0.1406` n `58` status `ready` deltaP `4.1968` edge `0.0014` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.1406` n `58` status `ready` deltaP `4.1968` edge `0.0014` maxDD `-0.1253`
- `market_context_high->index_4h` score `-0.1774` n `174` status `ready` deltaP `8.668` edge `0.008` maxDD `-1.4158`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

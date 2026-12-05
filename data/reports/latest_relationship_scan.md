# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T17:22:34.549920+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `3986`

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

- `market_context_high->unknown_4h` score `789.6029` n `58` status `ready` deltaP `2.0869` edge `65.793` maxDD `-0.2004`
- `market_context_high->unknown_1h` score `214.5489` n `58` status `ready` deltaP `3.887` edge `17.8618` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `62.473` n `58` status `ready` deltaP `65.2778` edge `4.7709` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `53.5997` n `58` status `ready` deltaP `63.0208` edge `4.0465` maxDD `0.0`
- `market_context_high->equity_24h` score `25.5051` n `58` status `ready` deltaP `34.5486` edge `1.8951` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `23.2906` n `58` status `ready` deltaP `49.8212` edge `1.6674` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `18.3762` n `58` status `ready` deltaP `43.7237` edge `1.3009` maxDD `-3.55`
- `market_context_high->commodity_24h` score `8.8661` n `58` status `ready` deltaP `41.9839` edge `0.5513` maxDD `-3.3879`
- `market_context_high->equity_4h` score `7.439` n `58` status `ready` deltaP `34.9769` edge `0.4146` maxDD `-1.229`
- `market_context_high->index_24h` score `5.4972` n `58` status `ready` deltaP `35.0694` edge `0.2243` maxDD `0.0`
- `market_context_high->index_4h` score `1.9998` n `58` status `ready` deltaP `21.0786` edge `0.0538` maxDD `-0.214`
- `market_context_high->crypto_major_1h` score `1.8006` n `58` status `ready` deltaP `9.7357` edge `0.2903` maxDD `-7.2824`
- `market_context_high->crypto_alt_1h` score `1.4757` n `58` status `ready` deltaP `8.2387` edge `0.234` maxDD `-5.6455`
- `market_context_high->commodity_4h` score `1.2392` n `58` status `ready` deltaP `13.052` edge `0.0925` maxDD `-1.0997`
- `market_context_high->fx_1h` score `0.2986` n `58` status `ready` deltaP `9.8131` edge `0.0012` maxDD `-0.2674`
- `market_context_high->index_1h` score `-0.1144` n `58` status `ready` deltaP `4.5788` edge `0.005` maxDD `-0.2714`
- `market_context_high->commodity_1h` score `-0.2104` n `58` status `ready` deltaP `3.9696` edge `0.0027` maxDD `-1.1581`
- `market_context_high->equity_1h` score `-0.4316` n `58` status `ready` deltaP `3.0818` edge `0.0274` maxDD `-3.0464`
- `market_context_high->fx_4h` score `-0.4825` n `58` status `ready` deltaP `5.7927` edge `-0.0083` maxDD `-1.3089`
- `market_context_high->fx_24h` score `-0.5645` n `58` status `ready` deltaP `13.0088` edge `0.0206` maxDD `-5.0429`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

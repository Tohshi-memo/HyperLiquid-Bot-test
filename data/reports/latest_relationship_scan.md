# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T15:37:24.962067+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `3933`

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

- `market_context_high->unknown_4h` score `747.4037` n `58` status `ready` deltaP `2.0869` edge `62.2764` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `60.2698` n `58` status `ready` deltaP `64.0625` edge `4.5954` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `51.688` n `58` status `ready` deltaP `61.8056` edge `3.8953` maxDD `0.0`
- `market_context_high->equity_24h` score `24.8415` n `58` status `ready` deltaP `33.3333` edge `1.8479` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `23.3152` n `58` status `ready` deltaP `50.2786` edge `1.6664` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `18.4318` n `58` status `ready` deltaP `44.0286` edge `1.3035` maxDD `-3.55`
- `market_context_high->commodity_24h` score `8.7401` n `58` status `ready` deltaP `40.7686` edge `0.5489` maxDD `-3.3879`
- `market_context_high->equity_4h` score `7.3722` n `58` status `ready` deltaP `34.3671` edge `0.4131` maxDD `-1.229`
- `market_context_high->index_24h` score `5.3387` n `58` status `ready` deltaP `33.8542` edge `0.2192` maxDD `0.0`
- `market_context_high->index_4h` score `1.9498` n `58` status `ready` deltaP `20.4688` edge `0.0537` maxDD `-0.214`
- `market_context_high->crypto_major_1h` score `1.8333` n `58` status `ready` deltaP `9.7357` edge `0.2945` maxDD `-7.2824`
- `market_context_high->crypto_alt_1h` score `1.5373` n `58` status `ready` deltaP `8.3884` edge `0.2409` maxDD `-5.6455`
- `market_context_high->commodity_4h` score `1.148` n `58` status `ready` deltaP `12.1373` edge `0.091` maxDD `-1.0997`
- `market_context_high->fx_1h` score `0.3391` n `58` status `ready` deltaP `10.5616` edge `0.0014` maxDD `-0.2674`
- `market_context_high->index_1h` score `-0.0773` n `58` status `ready` deltaP `5.0279` edge `0.0051` maxDD `-0.2714`
- `market_context_high->commodity_1h` score `-0.1941` n `58` status `ready` deltaP `4.269` edge `0.0028` maxDD `-1.1581`
- `market_context_high->fx_4h` score `-0.3936` n `58` status `ready` deltaP `6.8598` edge `-0.008` maxDD `-1.3089`
- `market_context_high->equity_1h` score `-0.434` n `58` status `ready` deltaP `3.0818` edge `0.0272` maxDD `-3.0464`
- `market_context_high->fx_24h` score `-0.6316` n `58` status `ready` deltaP `11.7935` edge `0.0201` maxDD `-5.0429`
- `market_context_high->metal_4h` score `-1.7278` n `58` status `ready` deltaP `-15.2228` edge `-0.0435` maxDD `-2.1226`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

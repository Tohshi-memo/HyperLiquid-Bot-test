# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T16:37:22.557303+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `3976`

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

- `market_context_high->unknown_4h` score `738.8765` n `58` status `ready` deltaP `2.0869` edge `61.5658` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `61.6118` n `58` status `ready` deltaP `64.7569` edge `4.7026` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `52.8512` n `58` status `ready` deltaP `62.5` edge `3.9876` maxDD `0.0`
- `market_context_high->equity_24h` score `25.2138` n `58` status `ready` deltaP `34.0278` edge `1.8743` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `23.4868` n `58` status `ready` deltaP `50.2786` edge `1.6807` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `18.5856` n `58` status `ready` deltaP `44.181` edge `1.3153` maxDD `-3.55`
- `market_context_high->commodity_24h` score `8.8101` n `58` status `ready` deltaP `41.4631` edge `0.5501` maxDD `-3.3879`
- `market_context_high->equity_4h` score `7.469` n `58` status `ready` deltaP `34.9769` edge `0.4171` maxDD `-1.229`
- `market_context_high->index_24h` score `5.4291` n `58` status `ready` deltaP `34.5486` edge `0.2221` maxDD `0.0`
- `market_context_high->index_4h` score `2.0034` n `58` status `ready` deltaP `21.0786` edge `0.0541` maxDD `-0.214`
- `market_context_high->crypto_major_1h` score `1.923` n `58` status `ready` deltaP `10.1848` edge `0.303` maxDD `-7.2824`
- `market_context_high->crypto_alt_1h` score `1.5996` n `58` status `ready` deltaP `8.6878` edge `0.2469` maxDD `-5.6455`
- `market_context_high->commodity_4h` score `1.2076` n `58` status `ready` deltaP `12.7471` edge `0.0919` maxDD `-1.0997`
- `market_context_high->fx_1h` score `0.3064` n `58` status `ready` deltaP `9.9628` edge `0.0012` maxDD `-0.2674`
- `market_context_high->index_1h` score `-0.0749` n `58` status `ready` deltaP `5.0279` edge `0.0053` maxDD `-0.2714`
- `market_context_high->commodity_1h` score `-0.1933` n `58` status `ready` deltaP `4.269` edge `0.0029` maxDD `-1.1581`
- `market_context_high->equity_1h` score `-0.3681` n `58` status `ready` deltaP `3.5309` edge `0.0297` maxDD `-3.0464`
- `market_context_high->fx_4h` score `-0.4447` n `58` status `ready` deltaP `6.25` edge `-0.0082` maxDD `-1.3089`
- `market_context_high->fx_24h` score `-0.594` n `58` status `ready` deltaP `12.488` edge `0.0203` maxDD `-5.0429`
- `market_context_high->metal_4h` score `-1.7104` n `58` status `ready` deltaP `-14.918` edge `-0.0433` maxDD `-2.1226`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

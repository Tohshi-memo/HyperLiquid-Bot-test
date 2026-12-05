# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T16:22:23.403722+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `3952`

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

- `market_context_high->unknown_4h` score `738.0401` n `58` status `ready` deltaP `2.0869` edge `61.4961` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `61.2775` n `58` status `ready` deltaP `64.5833` edge `4.6759` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `52.5637` n `58` status `ready` deltaP `62.3264` edge `3.9648` maxDD `0.0`
- `market_context_high->equity_24h` score `25.1099` n `58` status `ready` deltaP `33.8542` edge `1.8668` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `23.458` n `58` status `ready` deltaP `50.2786` edge `1.6783` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `18.5616` n `58` status `ready` deltaP `44.181` edge `1.3133` maxDD `-3.55`
- `market_context_high->commodity_24h` score `8.789` n `58` status `ready` deltaP `41.2895` edge `0.5495` maxDD `-3.3879`
- `market_context_high->equity_4h` score `7.4472` n `58` status `ready` deltaP `34.8244` edge `0.4163` maxDD `-1.229`
- `market_context_high->index_24h` score `5.4056` n `58` status `ready` deltaP `34.375` edge `0.2213` maxDD `0.0`
- `market_context_high->index_4h` score `1.99` n `58` status `ready` deltaP `20.9262` edge `0.054` maxDD `-0.214`
- `market_context_high->crypto_major_1h` score `1.9066` n `58` status `ready` deltaP `10.0351` edge `0.3019` maxDD `-7.2824`
- `market_context_high->crypto_alt_1h` score `1.5872` n `58` status `ready` deltaP `8.5381` edge `0.2463` maxDD `-5.6455`
- `market_context_high->commodity_4h` score `1.1918` n `58` status `ready` deltaP `12.5946` edge `0.0916` maxDD `-1.0997`
- `market_context_high->fx_1h` score `0.3149` n `58` status `ready` deltaP `10.1125` edge `0.0013` maxDD `-0.2674`
- `market_context_high->index_1h` score `-0.0749` n `58` status `ready` deltaP `5.0279` edge `0.0053` maxDD `-0.2714`
- `market_context_high->commodity_1h` score `-0.1941` n `58` status `ready` deltaP `4.269` edge `0.0028` maxDD `-1.1581`
- `market_context_high->equity_1h` score `-0.3849` n `58` status `ready` deltaP `3.3812` edge `0.0293` maxDD `-3.0464`
- `market_context_high->fx_4h` score `-0.4313` n `58` status `ready` deltaP `6.4024` edge `-0.0081` maxDD `-1.3089`
- `market_context_high->fx_24h` score `-0.603` n `58` status `ready` deltaP `12.3144` edge `0.0203` maxDD `-5.0429`
- `market_context_high->metal_4h` score `-1.7104` n `58` status `ready` deltaP `-14.918` edge `-0.0433` maxDD `-2.1226`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

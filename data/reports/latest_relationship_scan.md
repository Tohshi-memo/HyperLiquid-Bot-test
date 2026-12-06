# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T08:22:38.097352+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `56`

- Symbol pattern count: `5261`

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

- `market_context_high->unknown_4h` score `851.8525` n `46` status `ready` deltaP `3.811` edge `70.9623` maxDD `0.0`
- `market_context_high->unknown_1h` score `295.3881` n `46` status `ready` deltaP `3.736` edge `24.5994` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `69.7935` n `46` status `ready` deltaP `72.0486` edge `5.3358` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `60.2368` n `46` status `ready` deltaP `67.5347` edge `4.5695` maxDD `0.0`
- `market_context_high->equity_24h` score `29.7671` n `46` status `ready` deltaP `40.7986` edge `2.2086` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `27.1631` n `46` status `ready` deltaP `55.6005` edge `1.898` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `21.8362` n `46` status `ready` deltaP `50.4573` edge `1.4833` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `15.5641` n `53` status `ready` deltaP `35.1329` edge `1.126` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.8437` n `53` status `ready` deltaP `31.5894` edge `0.856` maxDD `-3.0365`
- `market_context_high->equity_4h` score `9.4475` n `46` status `ready` deltaP `40.6217` edge `0.5253` maxDD `-0.0388`
- `market_context_high->index_24h` score `6.6807` n `46` status `ready` deltaP `45.1389` edge `0.2558` maxDD `0.0`
- `market_context_high->commodity_24h` score `6.2835` n `46` status `ready` deltaP `36.9338` edge `0.6517` maxDD `-3.3879`
- `market_context_high->crypto_major_1h` score `5.019` n `46` status `ready` deltaP `13.7855` edge `0.3944` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `3.4719` n `46` status `ready` deltaP `9.8151` edge `0.2911` maxDD `-3.0436`
- `news_risk_high->commodity_4h` score `3.2991` n `53` status `ready` deltaP `39.3264` edge `0.037` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `3.2422` n `53` status `ready` deltaP `39.3264` edge `0.0263` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.8482` n `53` status `ready` deltaP `11.6936` edge `0.2878` maxDD `-8.2723`
- `market_context_high->index_4h` score `2.4867` n `46` status `ready` deltaP `24.7946` edge `0.0696` maxDD `-0.214`
- `news_risk_high->crypto_alt_1h` score `1.5984` n `53` status `ready` deltaP `6.1236` edge `0.1887` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.4213` n `53` status `ready` deltaP `21.8707` edge `0.0076` maxDD `-0.1305`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

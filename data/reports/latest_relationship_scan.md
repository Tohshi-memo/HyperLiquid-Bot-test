# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T08:37:36.899863+00:00`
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

- `market_context_high->unknown_4h` score `827.8213` n `45` status `ready` deltaP `3.811` edge `68.9597` maxDD `0.0`
- `market_context_high->unknown_1h` score `311.5827` n `45` status `ready` deltaP `3.6394` edge `25.9496` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `69.8386` n `45` status `ready` deltaP `72.2222` edge `5.3384` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `60.4187` n `45` status `ready` deltaP `67.7083` edge `4.5835` maxDD `0.0`
- `market_context_high->equity_24h` score `29.8794` n `45` status `ready` deltaP `40.9722` edge `2.2168` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `27.5531` n `45` status `ready` deltaP `55.7046` edge `1.9298` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `22.1398` n `45` status `ready` deltaP `50.4573` edge `1.5086` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `15.5811` n `53` status `ready` deltaP `35.2853` edge `1.1264` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.8353` n `53` status `ready` deltaP `31.5894` edge `0.8553` maxDD `-3.0365`
- `market_context_high->equity_4h` score `9.537` n `45` status `ready` deltaP `40.5251` edge `0.5334` maxDD `-0.0388`
- `market_context_high->index_24h` score `6.6826` n `45` status `ready` deltaP `45.3125` edge `0.2548` maxDD `0.0`
- `market_context_high->commodity_24h` score `6.329` n `45` status `ready` deltaP `36.3541` edge `0.6614` maxDD `-3.3879`
- `market_context_high->crypto_major_1h` score `5.3118` n `45` status `ready` deltaP `15.0898` edge `0.4101` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `3.7682` n `45` status `ready` deltaP `10.9215` edge `0.3011` maxDD `-2.7913`
- `news_risk_high->commodity_4h` score `3.2869` n `53` status `ready` deltaP `39.174` edge `0.037` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `3.23` n `53` status `ready` deltaP `39.174` edge `0.0263` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.8434` n `53` status `ready` deltaP `11.6936` edge `0.2874` maxDD `-8.2723`
- `market_context_high->index_4h` score `2.4725` n `45` status `ready` deltaP `24.5122` edge `0.0703` maxDD `-0.214`
- `news_risk_high->crypto_alt_1h` score `1.5793` n `53` status `ready` deltaP `5.9739` edge `0.1881` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.4079` n `53` status `ready` deltaP `21.7183` edge `0.0075` maxDD `-0.1305`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

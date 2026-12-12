# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T10:52:27.998058+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9985`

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

- `market_context_high->unknown_24h` score `847.8863` n `33` status `ready` deltaP `2.0833` edge `70.6433` maxDD `0.0`
- `market_context_high->unknown_4h` score `412.6027` n `33` status `ready` deltaP `3.2197` edge `34.3726` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `69.2892` n `46` status `ready` deltaP `48.0903` edge `5.4535` maxDD `0.0`
- `news_risk_high->unknown_1h` score `63.654` n `46` status `ready` deltaP `4.8555` edge `5.2875` maxDD `-0.5632`
- `news_risk_high->crypto_alt_24h` score `49.6854` n `46` status `ready` deltaP `34.0278` edge `3.9136` maxDD `0.0`
- `market_context_high->equity_24h` score `27.2059` n `33` status `ready` deltaP `40.1042` edge `1.9998` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `15.0676` n `33` status `ready` deltaP `40.7382` edge `1.0118` maxDD `-1.5535`
- `news_risk_high->equity_24h` score `14.7957` n `46` status `ready` deltaP `33.5825` edge `1.0263` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `11.3078` n `46` status `ready` deltaP `31.5814` edge `0.7707` maxDD `-2.1139`
- `news_risk_high->commodity_24h` score `8.3632` n `46` status `ready` deltaP `45.9692` edge `0.4394` maxDD `-0.5806`
- `news_risk_high->metal_24h` score `8.2697` n `46` status `ready` deltaP `57.0275` edge `0.3132` maxDD `-0.0059`
- `market_context_high->crypto_alt_24h` score `7.7019` n `33` status `ready` deltaP `30.9975` edge `0.4422` maxDD `-0.2287`
- `news_risk_high->crypto_alt_4h` score `6.0217` n `46` status `ready` deltaP `25.6694` edge `0.4103` maxDD `-3.0365`
- `news_risk_high->commodity_4h` score `5.1882` n `46` status `ready` deltaP `54.1092` edge `0.0844` maxDD `-0.0221`
- `news_risk_high->index_24h` score `4.8779` n `46` status `ready` deltaP `38.9719` edge `0.1515` maxDD `-0.0523`
- `market_context_high->crypto_alt_4h` score `4.4294` n `33` status `ready` deltaP `23.1661` edge `0.2654` maxDD `-2.0577`
- `market_context_high->crypto_major_1h` score `2.8032` n `33` status `ready` deltaP `9.4085` edge `0.2011` maxDD `-1.0848`
- `news_risk_high->fx_4h` score `2.4829` n `46` status `ready` deltaP `31.2765` edge `0.0165` maxDD `-0.1146`
- `market_context_high->index_24h` score `2.4367` n `33` status `ready` deltaP `16.9034` edge `0.1291` maxDD `-0.432`
- `market_context_high->fx_24h` score `2.385` n `33` status `ready` deltaP `29.7507` edge `0.0376` maxDD `-0.3081`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T14:22:27.712104+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10128`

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

- `market_context_high->unknown_24h` score `884.6915` n `33` status `ready` deltaP `2.0833` edge `73.7104` maxDD `0.0`
- `market_context_high->unknown_4h` score `419.4391` n `33` status `ready` deltaP `3.2197` edge `34.9423` maxDD `-0.5073`
- `news_risk_high->unknown_1h` score `76.1555` n `46` status `ready` deltaP `5.3046` edge `6.3263` maxDD `-0.5632`
- `news_risk_high->crypto_major_24h` score `70.704` n `46` status `ready` deltaP `48.0903` edge `5.5714` maxDD `0.0`
- `news_risk_high->crypto_alt_24h` score `51.6264` n `46` status `ready` deltaP `36.2847` edge `4.0603` maxDD `0.0`
- `market_context_high->equity_24h` score `27.4538` n `33` status `ready` deltaP `40.2778` edge `2.0193` maxDD `0.0`
- `news_risk_high->equity_24h` score `15.0436` n `46` status `ready` deltaP `33.7561` edge `1.0458` maxDD `-0.7099`
- `market_context_high->crypto_major_4h` score `14.7709` n `33` status `ready` deltaP `39.5187` edge `0.9952` maxDD `-1.5535`
- `news_risk_high->crypto_major_4h` score `11.0111` n `46` status `ready` deltaP `30.3619` edge `0.7541` maxDD `-2.1139`
- `market_context_high->crypto_alt_24h` score `9.6428` n `33` status `ready` deltaP `33.2544` edge `0.5889` maxDD `-0.2287`
- `news_risk_high->commodity_24h` score `8.7485` n `46` status `ready` deltaP `48.3998` edge `0.4553` maxDD `-0.5806`
- `news_risk_high->metal_24h` score `8.4132` n `46` status `ready` deltaP `58.4164` edge `0.3159` maxDD `-0.0059`
- `news_risk_high->crypto_alt_4h` score `6.0669` n `46` status `ready` deltaP `26.2792` edge `0.41` maxDD `-3.0365`
- `news_risk_high->commodity_4h` score `5.0387` n `46` status `ready` deltaP `52.5848` edge `0.0821` maxDD `-0.0221`
- `news_risk_high->index_24h` score `4.738` n `46` status `ready` deltaP `37.583` edge `0.1491` maxDD `-0.0523`
- `market_context_high->crypto_alt_4h` score `4.4746` n `33` status `ready` deltaP `23.7759` edge `0.2651` maxDD `-2.0577`
- `market_context_high->crypto_major_1h` score `2.7732` n `36` status `ready` deltaP `11.6434` edge `0.1837` maxDD `-1.0848`
- `market_context_high->fx_24h` score `2.6263` n `33` status `ready` deltaP `32.1812` edge `0.0415` maxDD `-0.3081`
- `news_risk_high->fx_4h` score `2.5597` n `46` status `ready` deltaP `32.1911` edge `0.0168` maxDD `-0.1146`
- `market_context_high->index_24h` score `2.2968` n `33` status `ready` deltaP `15.5145` edge `0.1267` maxDD `-0.432`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

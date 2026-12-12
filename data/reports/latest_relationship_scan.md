# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T14:52:25.239676+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10132`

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

- `market_context_high->unknown_24h` score `887.5499` n `33` status `ready` deltaP `2.0833` edge `73.9486` maxDD `0.0`
- `market_context_high->unknown_4h` score `420.0595` n `33` status `ready` deltaP `3.2197` edge `34.994` maxDD `-0.5073`
- `news_risk_high->unknown_1h` score `79.1831` n `46` status `ready` deltaP `5.3046` edge `6.5786` maxDD `-0.5632`
- `news_risk_high->crypto_major_24h` score `70.8408` n `46` status `ready` deltaP `48.0903` edge `5.5828` maxDD `0.0`
- `news_risk_high->crypto_alt_24h` score `51.8604` n `46` status `ready` deltaP `36.2847` edge `4.0798` maxDD `0.0`
- `market_context_high->equity_24h` score `27.449` n `33` status `ready` deltaP `40.2778` edge `2.0189` maxDD `0.0`
- `news_risk_high->equity_24h` score `15.0388` n `46` status `ready` deltaP `33.7561` edge `1.0454` maxDD `-0.7099`
- `market_context_high->crypto_major_4h` score `14.8213` n `33` status `ready` deltaP `39.5187` edge `0.9994` maxDD `-1.5535`
- `news_risk_high->crypto_major_4h` score `11.0615` n `46` status `ready` deltaP `30.3619` edge `0.7583` maxDD `-2.1139`
- `market_context_high->crypto_alt_24h` score `9.8768` n `33` status `ready` deltaP `33.2544` edge `0.6084` maxDD `-0.2287`
- `news_risk_high->commodity_24h` score `8.7919` n `46` status `ready` deltaP `48.747` edge `0.4566` maxDD `-0.5806`
- `news_risk_high->metal_24h` score `8.406` n `46` status `ready` deltaP `58.4164` edge `0.3153` maxDD `-0.0059`
- `news_risk_high->crypto_alt_4h` score `6.1329` n `46` status `ready` deltaP `26.2792` edge `0.4155` maxDD `-3.0365`
- `news_risk_high->commodity_4h` score `5.0387` n `46` status `ready` deltaP `52.5848` edge `0.0821` maxDD `-0.0221`
- `news_risk_high->index_24h` score `4.7344` n `46` status `ready` deltaP `37.583` edge `0.1488` maxDD `-0.0523`
- `market_context_high->crypto_alt_4h` score `4.5406` n `33` status `ready` deltaP `23.7759` edge `0.2706` maxDD `-2.0577`
- `market_context_high->crypto_major_1h` score `2.9372` n `38` status `ready` deltaP `13.2446` edge `0.1867` maxDD `-1.0848`
- `market_context_high->fx_24h` score `2.6601` n `33` status `ready` deltaP `32.5284` edge `0.042` maxDD `-0.3081`
- `news_risk_high->fx_4h` score `2.5609` n `46` status `ready` deltaP `32.1911` edge `0.0169` maxDD `-0.1146`
- `market_context_high->index_24h` score `2.2932` n `33` status `ready` deltaP `15.5145` edge `0.1264` maxDD `-0.432`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

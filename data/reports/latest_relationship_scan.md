# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T06:07:27.454381+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9712`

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

- `market_context_high->unknown_24h` score `741.0899` n `33` status `ready` deltaP `2.0833` edge `61.7436` maxDD `0.0`
- `market_context_high->unknown_4h` score `369.7605` n `33` status `ready` deltaP `2.4575` edge `30.8075` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `69.9047` n `46` status `ready` deltaP `50.1736` edge `5.4909` maxDD `0.0`
- `news_risk_high->unknown_1h` score `57.7357` n `46` status `ready` deltaP `3.8076` edge `4.8013` maxDD `-0.5632`
- `news_risk_high->crypto_alt_24h` score `50.0528` n `46` status `ready` deltaP `35.5903` edge `3.9338` maxDD `0.0`
- `market_context_high->equity_24h` score `28.13` n `33` status `ready` deltaP `42.5347` edge `2.0606` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `16.2664` n `33` status `ready` deltaP `42.5674` edge `1.0995` maxDD `-1.5535`
- `news_risk_high->equity_24h` score `15.7198` n `46` status `ready` deltaP `36.013` edge `1.0871` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `12.5066` n `46` status `ready` deltaP `33.4106` edge `0.8584` maxDD `-2.1139`
- `news_risk_high->metal_24h` score `8.484` n `46` status `ready` deltaP `58.4164` edge `0.3218` maxDD `-0.0059`
- `market_context_high->crypto_alt_24h` score `8.0693` n `33` status `ready` deltaP `32.56` edge `0.4624` maxDD `-0.2287`
- `news_risk_high->commodity_24h` score `7.749` n `46` status `ready` deltaP `42.6706` edge `0.4102` maxDD `-0.5806`
- `news_risk_high->crypto_alt_4h` score `6.7431` n `46` status `ready` deltaP `25.8219` edge `0.4694` maxDD `-3.0365`
- `news_risk_high->index_24h` score `5.2822` n `46` status `ready` deltaP `42.2705` edge `0.1632` maxDD `-0.0523`
- `market_context_high->crypto_alt_4h` score `5.1508` n `33` status `ready` deltaP `23.3186` edge `0.3245` maxDD `-2.0577`
- `news_risk_high->commodity_4h` score `5.0946` n `46` status `ready` deltaP `53.1945` edge `0.0827` maxDD `-0.0221`
- `market_context_high->crypto_major_1h` score `2.9351` n `33` status `ready` deltaP `9.8576` edge `0.2091` maxDD `-1.0848`
- `market_context_high->index_24h` score `2.841` n `33` status `ready` deltaP `20.202` edge `0.1408` maxDD `-0.432`
- `news_risk_high->fx_4h` score `2.5243` n `46` status `ready` deltaP `31.7338` edge `0.0169` maxDD `-0.1146`
- `news_risk_high->crypto_major_1h` score `2.3048` n `46` status `ready` deltaP `10.1211` edge `0.253` maxDD `-8.2723`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

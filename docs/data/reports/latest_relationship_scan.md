# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T07:22:30.380101+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9762`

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

- `market_context_high->unknown_24h` score `766.6595` n `33` status `ready` deltaP `2.0833` edge `63.8744` maxDD `0.0`
- `market_context_high->unknown_4h` score `370.0995` n `33` status `ready` deltaP `2.9148` edge `30.8327` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `69.6816` n `46` status `ready` deltaP `49.3056` edge `5.4781` maxDD `0.0`
- `news_risk_high->unknown_1h` score `56.3988` n `46` status `ready` deltaP `4.4064` edge `4.6859` maxDD `-0.5632`
- `news_risk_high->crypto_alt_24h` score `49.8262` n `46` status `ready` deltaP `34.7222` edge `3.9207` maxDD `0.0`
- `market_context_high->equity_24h` score `27.8265` n `33` status `ready` deltaP `41.6667` edge `2.0411` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `16.1216` n `33` status `ready` deltaP `41.9577` edge `1.0915` maxDD `-1.5535`
- `news_risk_high->equity_24h` score `15.4163` n `46` status `ready` deltaP `35.145` edge `1.0676` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `12.3618` n `46` status `ready` deltaP `32.8009` edge `0.8504` maxDD `-2.1139`
- `news_risk_high->metal_24h` score `8.3546` n `46` status `ready` deltaP `57.5483` edge `0.3168` maxDD `-0.0059`
- `news_risk_high->commodity_24h` score `7.924` n `46` status `ready` deltaP `43.5387` edge `0.419` maxDD `-0.5806`
- `market_context_high->crypto_alt_24h` score `7.8426` n `33` status `ready` deltaP `31.6919` edge `0.4493` maxDD `-0.2287`
- `news_risk_high->crypto_alt_4h` score `6.6865` n `46` status `ready` deltaP `25.6694` edge `0.4657` maxDD `-3.0365`
- `news_risk_high->index_24h` score `5.1732` n `46` status `ready` deltaP `41.4025` edge `0.1599` maxDD `-0.0523`
- `news_risk_high->commodity_4h` score `5.17` n `46` status `ready` deltaP `53.9567` edge `0.0839` maxDD `-0.0221`
- `market_context_high->crypto_alt_4h` score `5.0942` n `33` status `ready` deltaP `23.1661` edge `0.3208` maxDD `-2.0577`
- `market_context_high->crypto_major_1h` score `2.9639` n `33` status `ready` deltaP `9.8576` edge `0.2115` maxDD `-1.0848`
- `market_context_high->index_24h` score `2.7319` n `33` status `ready` deltaP `19.334` edge `0.1375` maxDD `-0.432`
- `news_risk_high->fx_4h` score `2.4853` n `46` status `ready` deltaP `31.2765` edge `0.0167` maxDD `-0.1146`
- `news_risk_high->crypto_major_1h` score `2.3336` n `46` status `ready` deltaP `10.1211` edge `0.2554` maxDD `-8.2723`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

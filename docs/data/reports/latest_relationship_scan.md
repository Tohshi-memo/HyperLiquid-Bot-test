# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T06:22:41.785110+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9718`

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

- `market_context_high->unknown_24h` score `746.2091` n `33` status `ready` deltaP `2.0833` edge `62.1702` maxDD `0.0`
- `market_context_high->unknown_4h` score `369.8049` n `33` status `ready` deltaP `2.4575` edge `30.8112` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `69.862` n `46` status `ready` deltaP `50.0` edge `5.4885` maxDD `0.0`
- `news_risk_high->unknown_1h` score `57.7513` n `46` status `ready` deltaP `3.9573` edge `4.8016` maxDD `-0.5632`
- `news_risk_high->crypto_alt_24h` score `50.0053` n `46` status `ready` deltaP `35.4167` edge `3.931` maxDD `0.0`
- `market_context_high->equity_24h` score `28.0681` n `33` status `ready` deltaP `42.3611` edge `2.0566` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `16.2398` n `33` status `ready` deltaP `42.415` edge `1.0983` maxDD `-1.5535`
- `news_risk_high->equity_24h` score `15.6579` n `46` status `ready` deltaP `35.8394` edge `1.0831` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `12.48` n `46` status `ready` deltaP `33.2582` edge `0.8572` maxDD `-2.1139`
- `news_risk_high->metal_24h` score `8.4557` n `46` status `ready` deltaP `58.2428` edge `0.3206` maxDD `-0.0059`
- `market_context_high->crypto_alt_24h` score `8.0218` n `33` status `ready` deltaP `32.3864` edge `0.4596` maxDD `-0.2287`
- `news_risk_high->commodity_24h` score `7.7844` n `46` status `ready` deltaP `42.8442` edge `0.412` maxDD `-0.5806`
- `news_risk_high->crypto_alt_4h` score `6.7237` n `46` status `ready` deltaP `25.6694` edge `0.4688` maxDD `-3.0365`
- `news_risk_high->index_24h` score `5.2611` n `46` status `ready` deltaP `42.0969` edge `0.1626` maxDD `-0.0523`
- `market_context_high->crypto_alt_4h` score `5.1314` n `33` status `ready` deltaP `23.1661` edge `0.3239` maxDD `-2.0577`
- `news_risk_high->commodity_4h` score `5.1104` n `46` status `ready` deltaP `53.347` edge `0.083` maxDD `-0.0221`
- `market_context_high->crypto_major_1h` score `2.9447` n `33` status `ready` deltaP `9.8576` edge `0.2099` maxDD `-1.0848`
- `market_context_high->index_24h` score `2.8199` n `33` status `ready` deltaP `20.0284` edge `0.1402` maxDD `-0.432`
- `news_risk_high->fx_4h` score `2.5243` n `46` status `ready` deltaP `31.7338` edge `0.0169` maxDD `-0.1146`
- `news_risk_high->crypto_major_1h` score `2.3144` n `46` status `ready` deltaP `10.1211` edge `0.2538` maxDD `-8.2723`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

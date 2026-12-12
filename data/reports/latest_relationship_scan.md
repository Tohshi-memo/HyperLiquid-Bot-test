# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T09:22:24.884667+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9973`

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

- `market_context_high->unknown_24h` score `816.9707` n `33` status `ready` deltaP `2.0833` edge `68.067` maxDD `0.0`
- `market_context_high->unknown_4h` score `393.0751` n `33` status `ready` deltaP `3.2197` edge `32.7453` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `69.2803` n `46` status `ready` deltaP `48.2639` edge `5.4516` maxDD `0.0`
- `news_risk_high->unknown_1h` score `57.2352` n `46` status `ready` deltaP `4.4064` edge `4.7556` maxDD `-0.5632`
- `news_risk_high->crypto_alt_24h` score `49.5347` n `46` status `ready` deltaP `33.8542` edge `3.9022` maxDD `0.0`
- `market_context_high->equity_24h` score `27.3218` n `33` status `ready` deltaP `40.2778` edge `2.0083` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `15.5878` n `33` status `ready` deltaP `41.1955` edge `1.0521` maxDD `-1.5535`
- `news_risk_high->equity_24h` score `14.9116` n `46` status `ready` deltaP `33.7561` edge `1.0348` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `11.828` n `46` status `ready` deltaP `32.0387` edge `0.811` maxDD `-2.1139`
- `news_risk_high->metal_24h` score `8.2582` n `46` status `ready` deltaP `56.8539` edge `0.3134` maxDD `-0.0059`
- `news_risk_high->commodity_24h` score `8.1827` n `46` status `ready` deltaP `44.9276` edge `0.4313` maxDD `-0.5806`
- `market_context_high->crypto_alt_24h` score `7.5512` n `33` status `ready` deltaP `30.8239` edge `0.4308` maxDD `-0.2287`
- `news_risk_high->crypto_alt_4h` score `6.3877` n `46` status `ready` deltaP `25.6694` edge `0.4408` maxDD `-3.0365`
- `news_risk_high->commodity_4h` score `5.243` n `46` status `ready` deltaP `54.7189` edge `0.0849` maxDD `-0.0221`
- `news_risk_high->index_24h` score `4.9936` n `46` status `ready` deltaP `40.0136` edge `0.1542` maxDD `-0.0523`
- `market_context_high->crypto_alt_4h` score `4.7954` n `33` status `ready` deltaP `23.1661` edge `0.2959` maxDD `-2.0577`
- `market_context_high->crypto_major_1h` score `2.9075` n `33` status `ready` deltaP `9.8576` edge `0.2068` maxDD `-1.0848`
- `market_context_high->index_24h` score `2.5524` n `33` status `ready` deltaP `17.9451` edge `0.1318` maxDD `-0.432`
- `news_risk_high->fx_4h` score `2.4829` n `46` status `ready` deltaP `31.2765` edge `0.0165` maxDD `-0.1146`
- `news_risk_high->crypto_major_1h` score `2.2772` n `46` status `ready` deltaP `10.1211` edge `0.2507` maxDD `-8.2723`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

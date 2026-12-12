# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T12:07:26.004666+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9845`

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

- `market_context_high->unknown_24h` score `868.8107` n `33` status `ready` deltaP `2.0833` edge `72.387` maxDD `0.0`
- `market_context_high->unknown_4h` score `425.4139` n `33` status `ready` deltaP `3.2197` edge `35.4402` maxDD `-0.5073`
- `news_risk_high->unknown_1h` score `75.6383` n `46` status `ready` deltaP `5.1549` edge `6.2842` maxDD `-0.5632`
- `news_risk_high->crypto_major_24h` score `69.5028` n `46` status `ready` deltaP `48.0903` edge `5.4713` maxDD `0.0`
- `news_risk_high->crypto_alt_24h` score `50.0957` n `46` status `ready` deltaP `34.8958` edge `3.942` maxDD `0.0`
- `market_context_high->equity_24h` score `27.2714` n `33` status `ready` deltaP `40.2778` edge `2.0041` maxDD `0.0`
- `news_risk_high->equity_24h` score `14.8612` n `46` status `ready` deltaP `33.7561` edge `1.0306` maxDD `-0.7099`
- `market_context_high->crypto_major_4h` score `14.756` n `33` status `ready` deltaP `40.1284` edge `0.9899` maxDD `-1.5535`
- `news_risk_high->crypto_major_4h` score `10.9962` n `46` status `ready` deltaP `30.9716` edge `0.7488` maxDD `-2.1139`
- `news_risk_high->commodity_24h` score `8.4987` n `46` status `ready` deltaP `46.8373` edge `0.4449` maxDD `-0.5806`
- `news_risk_high->metal_24h` score `8.3397` n `46` status `ready` deltaP `57.7219` edge `0.3144` maxDD `-0.0059`
- `market_context_high->crypto_alt_24h` score `8.1121` n `33` status `ready` deltaP `31.8655` edge `0.4706` maxDD `-0.2287`
- `news_risk_high->crypto_alt_4h` score `5.8381` n `46` status `ready` deltaP `25.6694` edge `0.395` maxDD `-3.0365`
- `news_risk_high->commodity_4h` score `5.131` n `46` status `ready` deltaP `53.4994` edge `0.0837` maxDD `-0.0221`
- `news_risk_high->index_24h` score `4.7953` n `46` status `ready` deltaP `38.1039` edge `0.1504` maxDD `-0.0523`
- `market_context_high->crypto_alt_4h` score `4.2458` n `33` status `ready` deltaP `23.1661` edge `0.2501` maxDD `-2.0577`
- `market_context_high->crypto_major_1h` score `2.6245` n `33` status `ready` deltaP `8.8097` edge `0.1902` maxDD `-1.0848`
- `news_risk_high->fx_4h` score `2.5073` n `46` status `ready` deltaP `31.5814` edge `0.0165` maxDD `-0.1146`
- `market_context_high->fx_24h` score `2.4725` n `33` status `ready` deltaP `30.6187` edge `0.0391` maxDD `-0.3081`
- `market_context_high->index_24h` score `2.354` n `33` status `ready` deltaP `16.0354` edge `0.128` maxDD `-0.432`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

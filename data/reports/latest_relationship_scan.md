# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T08:07:27.045795+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10230`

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

- `market_context_high->unknown_24h` score `781.9859` n `33` status `ready` deltaP `2.0833` edge `65.1516` maxDD `0.0`
- `market_context_high->unknown_4h` score `376.3819` n `33` status `ready` deltaP `3.2197` edge `31.3542` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `69.4936` n `46` status `ready` deltaP `48.7847` edge `5.4659` maxDD `0.0`
- `news_risk_high->unknown_1h` score `56.532` n `46` status `ready` deltaP `4.5561` edge `4.696` maxDD `-0.5632`
- `news_risk_high->crypto_alt_24h` score `49.6837` n `46` status `ready` deltaP `34.2014` edge `3.9123` maxDD `0.0`
- `market_context_high->equity_24h` score `27.6349` n `33` status `ready` deltaP `41.1458` edge `2.0286` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `15.971` n `33` status `ready` deltaP `41.5004` edge `1.082` maxDD `-1.5535`
- `news_risk_high->equity_24h` score `15.2246` n `46` status `ready` deltaP `34.6241` edge `1.0551` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `12.2112` n `46` status `ready` deltaP `32.3436` edge `0.8409` maxDD `-2.1139`
- `news_risk_high->metal_24h` score `8.2913` n `46` status `ready` deltaP `57.0275` edge `0.315` maxDD `-0.0059`
- `news_risk_high->commodity_24h` score `8.0197` n `46` status `ready` deltaP `44.0595` edge `0.4235` maxDD `-0.5806`
- `market_context_high->crypto_alt_24h` score `7.7002` n `33` status `ready` deltaP `31.1711` edge `0.4409` maxDD `-0.2287`
- `news_risk_high->crypto_alt_4h` score `6.6325` n `46` status `ready` deltaP `25.6694` edge `0.4612` maxDD `-3.0365`
- `news_risk_high->commodity_4h` score `5.2102` n `46` status `ready` deltaP `54.4141` edge `0.0842` maxDD `-0.0221`
- `news_risk_high->index_24h` score `5.1051` n `46` status `ready` deltaP `40.8817` edge `0.1577` maxDD `-0.0523`
- `market_context_high->crypto_alt_4h` score `5.0402` n `33` status `ready` deltaP `23.1661` edge `0.3163` maxDD `-2.0577`
- `market_context_high->crypto_major_1h` score `2.9687` n `33` status `ready` deltaP `9.8576` edge `0.2119` maxDD `-1.0848`
- `market_context_high->index_24h` score `2.6639` n `33` status `ready` deltaP `18.8132` edge `0.1353` maxDD `-0.432`
- `news_risk_high->fx_4h` score `2.4841` n `46` status `ready` deltaP `31.2765` edge `0.0166` maxDD `-0.1146`
- `news_risk_high->crypto_major_1h` score `2.3384` n `46` status `ready` deltaP `10.1211` edge `0.2558` maxDD `-8.2723`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T13:52:25.294563+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10096`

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

- `market_context_high->unknown_24h` score `881.8271` n `33` status `ready` deltaP `2.0833` edge `73.4717` maxDD `0.0`
- `market_context_high->unknown_4h` score `425.2171` n `33` status `ready` deltaP `3.2197` edge `35.4238` maxDD `-0.5073`
- `news_risk_high->unknown_1h` score `73.0547` n `46` status `ready` deltaP `5.1549` edge `6.0689` maxDD `-0.5632`
- `news_risk_high->crypto_major_24h` score `70.4448` n `46` status `ready` deltaP `48.0903` edge `5.5498` maxDD `0.0`
- `news_risk_high->crypto_alt_24h` score `51.2957` n `46` status `ready` deltaP `36.1111` edge `4.0339` maxDD `0.0`
- `market_context_high->equity_24h` score `27.413` n `33` status `ready` deltaP `40.2778` edge `2.0159` maxDD `0.0`
- `news_risk_high->equity_24h` score `15.0028` n `46` status `ready` deltaP `33.7561` edge `1.0424` maxDD `-0.7099`
- `market_context_high->crypto_major_4h` score `14.6413` n `33` status `ready` deltaP `39.5187` edge `0.9844` maxDD `-1.5535`
- `news_risk_high->crypto_major_4h` score `10.8815` n `46` status `ready` deltaP `30.3619` edge `0.7433` maxDD `-2.1139`
- `market_context_high->crypto_alt_24h` score `9.3122` n `33` status `ready` deltaP `33.0808` edge `0.5625` maxDD `-0.2287`
- `news_risk_high->commodity_24h` score `8.6943` n `46` status `ready` deltaP `48.0526` edge `0.4531` maxDD `-0.5806`
- `news_risk_high->metal_24h` score `8.412` n `46` status `ready` deltaP `58.4164` edge `0.3158` maxDD `-0.0059`
- `news_risk_high->crypto_alt_4h` score `5.9275` n `46` status `ready` deltaP `26.1268` edge `0.3994` maxDD `-3.0365`
- `news_risk_high->commodity_4h` score `5.0387` n `46` status `ready` deltaP `52.5848` edge `0.0821` maxDD `-0.0221`
- `news_risk_high->index_24h` score `4.7416` n `46` status `ready` deltaP `37.583` edge `0.1494` maxDD `-0.0523`
- `market_context_high->crypto_alt_4h` score `4.3352` n `33` status `ready` deltaP `23.6235` edge `0.2545` maxDD `-2.0577`
- `market_context_high->fx_24h` score `2.5925` n `33` status `ready` deltaP `31.834` edge `0.041` maxDD `-0.3081`
- `news_risk_high->fx_4h` score `2.5585` n `46` status `ready` deltaP `32.1911` edge `0.0167` maxDD `-0.1146`
- `market_context_high->crypto_major_1h` score `2.548` n `34` status `ready` deltaP `9.5192` edge `0.1791` maxDD `-1.0848`
- `market_context_high->index_24h` score `2.3004` n `33` status `ready` deltaP `15.5145` edge `0.127` maxDD `-0.432`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

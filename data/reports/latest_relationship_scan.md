# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T12:52:30.881821+00:00`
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

- `market_context_high->unknown_24h` score `876.2279` n `33` status `ready` deltaP `2.0833` edge `73.0051` maxDD `0.0`
- `market_context_high->unknown_4h` score `437.1991` n `33` status `ready` deltaP `3.2197` edge `36.4223` maxDD `-0.5073`
- `news_risk_high->unknown_1h` score `81.3443` n `46` status `ready` deltaP `5.1549` edge `6.7597` maxDD `-0.5632`
- `news_risk_high->crypto_major_24h` score `69.7284` n `46` status `ready` deltaP `48.0903` edge `5.4901` maxDD `0.0`
- `news_risk_high->crypto_alt_24h` score `50.4625` n `46` status `ready` deltaP `35.4167` edge `3.9691` maxDD `0.0`
- `market_context_high->equity_24h` score `27.3038` n `33` status `ready` deltaP `40.2778` edge `2.0068` maxDD `0.0`
- `news_risk_high->equity_24h` score `14.8936` n `46` status `ready` deltaP `33.7561` edge `1.0333` maxDD `-0.7099`
- `market_context_high->crypto_major_4h` score `14.5575` n `33` status `ready` deltaP `39.6711` edge `0.9764` maxDD `-1.5535`
- `news_risk_high->crypto_major_4h` score `10.7977` n `46` status `ready` deltaP `30.5143` edge `0.7353` maxDD `-2.1139`
- `news_risk_high->commodity_24h` score `8.5728` n `46` status `ready` deltaP `47.3581` edge `0.4476` maxDD `-0.5806`
- `market_context_high->crypto_alt_24h` score `8.479` n `33` status `ready` deltaP `32.3864` edge `0.4977` maxDD `-0.2287`
- `news_risk_high->metal_24h` score `8.3747` n `46` status `ready` deltaP `58.0692` edge `0.315` maxDD `-0.0059`
- `news_risk_high->crypto_alt_4h` score `5.7313` n `46` status `ready` deltaP `25.6694` edge `0.3861` maxDD `-3.0365`
- `news_risk_high->commodity_4h` score `5.0861` n `46` status `ready` deltaP `53.0421` edge `0.083` maxDD `-0.0221`
- `news_risk_high->index_24h` score `4.7464` n `46` status `ready` deltaP `37.583` edge `0.1498` maxDD `-0.0523`
- `market_context_high->crypto_alt_4h` score `4.139` n `33` status `ready` deltaP `23.1661` edge `0.2412` maxDD `-2.0577`
- `news_risk_high->fx_4h` score `2.5329` n `46` status `ready` deltaP `31.8863` edge `0.0166` maxDD `-0.1146`
- `market_context_high->fx_24h` score `2.5237` n `33` status `ready` deltaP `31.1395` edge `0.0399` maxDD `-0.3081`
- `market_context_high->crypto_major_1h` score `2.4445` n `33` status `ready` deltaP `8.5103` edge `0.1772` maxDD `-1.0848`
- `market_context_high->index_24h` score `2.3052` n `33` status `ready` deltaP `15.5145` edge `0.1274` maxDD `-0.432`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

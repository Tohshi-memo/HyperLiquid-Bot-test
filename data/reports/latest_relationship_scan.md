# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T14:07:27.759923+00:00`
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

- `market_context_high->unknown_24h` score `883.2311` n `33` status `ready` deltaP `2.0833` edge `73.5887` maxDD `0.0`
- `market_context_high->unknown_4h` score `422.3935` n `33` status `ready` deltaP `3.2197` edge `35.1885` maxDD `-0.5073`
- `news_risk_high->unknown_1h` score `76.0343` n `46` status `ready` deltaP `5.3046` edge `6.3162` maxDD `-0.5632`
- `news_risk_high->crypto_major_24h` score `70.578` n `46` status `ready` deltaP `48.0903` edge `5.5609` maxDD `0.0`
- `news_risk_high->crypto_alt_24h` score `51.4589` n `46` status `ready` deltaP `36.1111` edge `4.0475` maxDD `0.0`
- `market_context_high->equity_24h` score `27.4358` n `33` status `ready` deltaP `40.2778` edge `2.0178` maxDD `0.0`
- `news_risk_high->equity_24h` score `15.0256` n `46` status `ready` deltaP `33.7561` edge `1.0443` maxDD `-0.7099`
- `market_context_high->crypto_major_4h` score `14.7073` n `33` status `ready` deltaP `39.5187` edge `0.9899` maxDD `-1.5535`
- `news_risk_high->crypto_major_4h` score `10.9475` n `46` status `ready` deltaP `30.3619` edge `0.7488` maxDD `-2.1139`
- `market_context_high->crypto_alt_24h` score `9.4754` n `33` status `ready` deltaP `33.0808` edge `0.5761` maxDD `-0.2287`
- `news_risk_high->commodity_24h` score `8.7226` n `46` status `ready` deltaP `48.2262` edge `0.4543` maxDD `-0.5806`
- `news_risk_high->metal_24h` score `8.412` n `46` status `ready` deltaP `58.4164` edge `0.3158` maxDD `-0.0059`
- `news_risk_high->crypto_alt_4h` score `5.9935` n `46` status `ready` deltaP `26.1268` edge `0.4049` maxDD `-3.0365`
- `news_risk_high->commodity_4h` score `5.0387` n `46` status `ready` deltaP `52.5848` edge `0.0821` maxDD `-0.0221`
- `news_risk_high->index_24h` score `4.7404` n `46` status `ready` deltaP `37.583` edge `0.1493` maxDD `-0.0523`
- `market_context_high->crypto_alt_4h` score `4.4012` n `33` status `ready` deltaP `23.6235` edge `0.26` maxDD `-2.0577`
- `market_context_high->crypto_major_1h` score `2.657` n `35` status `ready` deltaP `10.6116` edge `0.1809` maxDD `-1.0848`
- `market_context_high->fx_24h` score `2.61` n `33` status `ready` deltaP `32.0076` edge `0.0413` maxDD `-0.3081`
- `news_risk_high->fx_4h` score `2.5597` n `46` status `ready` deltaP `32.1911` edge `0.0168` maxDD `-0.1146`
- `market_context_high->index_24h` score `2.2992` n `33` status `ready` deltaP `15.5145` edge `0.1269` maxDD `-0.432`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

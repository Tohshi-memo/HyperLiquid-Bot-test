# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T13:37:35.329695+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9860`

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

- `market_context_high->unknown_24h` score `880.4159` n `33` status `ready` deltaP `2.0833` edge `73.3541` maxDD `0.0`
- `market_context_high->unknown_4h` score `427.9891` n `33` status `ready` deltaP `3.2197` edge `35.6548` maxDD `-0.5073`
- `news_risk_high->unknown_1h` score `73.0067` n `46` status `ready` deltaP `5.1549` edge `6.0649` maxDD `-0.5632`
- `news_risk_high->crypto_major_24h` score `70.2624` n `46` status `ready` deltaP `48.0903` edge `5.5346` maxDD `0.0`
- `news_risk_high->crypto_alt_24h` score `51.079` n `46` status `ready` deltaP `35.9375` edge `4.017` maxDD `0.0`
- `market_context_high->equity_24h` score `27.3806` n `33` status `ready` deltaP `40.2778` edge `2.0132` maxDD `0.0`
- `news_risk_high->equity_24h` score `14.9704` n `46` status `ready` deltaP `33.7561` edge `1.0397` maxDD `-0.7099`
- `market_context_high->crypto_major_4h` score `14.5729` n `33` status `ready` deltaP `39.5187` edge `0.9787` maxDD `-1.5535`
- `news_risk_high->crypto_major_4h` score `10.8131` n `46` status `ready` deltaP `30.3619` edge `0.7376` maxDD `-2.1139`
- `market_context_high->crypto_alt_24h` score `9.0955` n `33` status `ready` deltaP `32.9072` edge `0.5456` maxDD `-0.2287`
- `news_risk_high->commodity_24h` score `8.6636` n `46` status `ready` deltaP `47.879` edge `0.4517` maxDD `-0.5806`
- `news_risk_high->metal_24h` score `8.4108` n `46` status `ready` deltaP `58.4164` edge `0.3157` maxDD `-0.0059`
- `news_risk_high->crypto_alt_4h` score `5.8313` n `46` status `ready` deltaP `25.9743` edge `0.3924` maxDD `-3.0365`
- `news_risk_high->commodity_4h` score `5.0411` n `46` status `ready` deltaP `52.5848` edge `0.0823` maxDD `-0.0221`
- `news_risk_high->index_24h` score `4.7428` n `46` status `ready` deltaP `37.583` edge `0.1495` maxDD `-0.0523`
- `market_context_high->crypto_alt_4h` score `4.239` n `33` status `ready` deltaP `23.471` edge `0.2475` maxDD `-2.0577`
- `market_context_high->fx_24h` score `2.575` n `33` status `ready` deltaP `31.6604` edge `0.0407` maxDD `-0.3081`
- `news_risk_high->fx_4h` score `2.5585` n `46` status `ready` deltaP `32.1911` edge `0.0167` maxDD `-0.1146`
- `market_context_high->crypto_major_1h` score `2.4493` n `33` status `ready` deltaP `8.3606` edge `0.1786` maxDD `-1.0848`
- `market_context_high->index_24h` score `2.3016` n `33` status `ready` deltaP `15.5145` edge `0.1271` maxDD `-0.432`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

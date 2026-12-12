# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T08:37:26.196693+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9955`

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

- `market_context_high->unknown_24h` score `801.3599` n `33` status `ready` deltaP `2.0833` edge `66.7661` maxDD `0.0`
- `market_context_high->unknown_4h` score `382.5355` n `33` status `ready` deltaP `3.2197` edge `31.867` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `69.448` n `46` status `ready` deltaP `48.7847` edge `5.4621` maxDD `0.0`
- `news_risk_high->unknown_1h` score `56.532` n `46` status `ready` deltaP `4.5561` edge `4.696` maxDD `-0.5632`
- `news_risk_high->crypto_alt_24h` score `49.6405` n `46` status `ready` deltaP `34.2014` edge `3.9087` maxDD `0.0`
- `market_context_high->equity_24h` score `27.5099` n `33` status `ready` deltaP `40.7986` edge `2.0205` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `15.8544` n `33` status `ready` deltaP `41.3479` edge `1.0733` maxDD `-1.5535`
- `news_risk_high->equity_24h` score `15.0997` n `46` status `ready` deltaP `34.2769` edge `1.047` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `12.0946` n `46` status `ready` deltaP `32.1911` edge `0.8322` maxDD `-2.1139`
- `news_risk_high->metal_24h` score `8.2817` n `46` status `ready` deltaP `57.0275` edge `0.3142` maxDD `-0.0059`
- `news_risk_high->commodity_24h` score `8.0834` n `46` status `ready` deltaP `44.4067` edge `0.4265` maxDD `-0.5806`
- `market_context_high->crypto_alt_24h` score `7.657` n `33` status `ready` deltaP `31.1711` edge `0.4373` maxDD `-0.2287`
- `news_risk_high->crypto_alt_4h` score `6.5653` n `46` status `ready` deltaP `25.6694` edge `0.4556` maxDD `-3.0365`
- `news_risk_high->commodity_4h` score `5.226` n `46` status `ready` deltaP `54.5665` edge `0.0845` maxDD `-0.0221`
- `news_risk_high->index_24h` score `5.0605` n `46` status `ready` deltaP `40.5344` edge `0.1563` maxDD `-0.0523`
- `market_context_high->crypto_alt_4h` score `4.973` n `33` status `ready` deltaP `23.1661` edge `0.3107` maxDD `-2.0577`
- `market_context_high->crypto_major_1h` score `3.007` n `33` status `ready` deltaP `10.157` edge `0.2131` maxDD `-1.0848`
- `market_context_high->index_24h` score `2.6193` n `33` status `ready` deltaP `18.4659` edge `0.1339` maxDD `-0.432`
- `news_risk_high->fx_4h` score `2.4841` n `46` status `ready` deltaP `31.2765` edge `0.0166` maxDD `-0.1146`
- `news_risk_high->crypto_major_1h` score `2.3768` n `46` status `ready` deltaP `10.4205` edge `0.257` maxDD `-8.2723`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

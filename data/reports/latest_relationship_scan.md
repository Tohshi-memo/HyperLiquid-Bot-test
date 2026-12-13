# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-13T19:22:29.020574+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `10490`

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

- `news_risk_high->unknown_4h` score `743.9194` n `32` status `ready` deltaP `0.0` edge `62.0005` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `486.4168` n `52` status `ready` deltaP `1.9097` edge `40.522` maxDD `0.0`
- `market_context_high->unknown_4h` score `205.1888` n `57` status `ready` deltaP `4.4956` edge `17.0796` maxDD `-0.5073`
- `market_context_high->unknown_1h` score `51.0346` n `57` status `ready` deltaP `3.2462` edge `4.2383` maxDD `-0.231`
- `market_context_high->equity_24h` score `16.7241` n `52` status `ready` deltaP `32.2917` edge `1.1784` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `13.928` n `52` status `ready` deltaP `30.6624` edge `0.9823` maxDD `-0.7506`
- `market_context_high->crypto_major_24h` score `6.7324` n `52` status `ready` deltaP `17.6816` edge `0.6898` maxDD `-16.7312`
- `market_context_high->metal_24h` score `3.2729` n `52` status `ready` deltaP `22.6896` edge `0.1685` maxDD `-1.0949`
- `market_context_high->crypto_alt_4h` score `2.8717` n `57` status `ready` deltaP `12.6979` edge `0.2411` maxDD `-3.5821`
- `market_context_high->index_24h` score `2.7098` n `52` status `ready` deltaP `24.5326` edge `0.101` maxDD `-0.432`
- `market_context_high->crypto_major_4h` score `2.0574` n `57` status `ready` deltaP `7.5124` edge `0.4792` maxDD `-13.5743`
- `market_context_high->metal_4h` score `1.7318` n `57` status `ready` deltaP `16.5143` edge `0.059` maxDD `-0.3158`
- `market_context_high->fx_4h` score `1.656` n `57` status `ready` deltaP `22.4647` edge `0.0194` maxDD `-0.1598`
- `news_risk_high->metal_4h` score `1.6449` n `32` status `ready` deltaP `21.7226` edge `0.0264` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `1.4556` n `57` status `ready` deltaP `12.4934` edge `0.0806` maxDD `-2.0741`
- `market_context_high->fx_24h` score `1.2504` n `52` status `ready` deltaP `26.0684` edge `0.0237` maxDD `-0.3081`
- `news_risk_high->commodity_4h` score `0.8985` n `32` status `ready` deltaP `13.4146` edge `0.0541` maxDD `-0.2669`
- `market_context_high->crypto_major_1h` score `0.6396` n `57` status `ready` deltaP `3.7452` edge `0.1249` maxDD `-2.4297`
- `market_context_high->commodity_1h` score `0.4848` n `57` status `ready` deltaP `14.6733` edge `0.0023` maxDD `-1.4446`
- `news_risk_high->metal_1h` score `0.3605` n `39` status `ready` deltaP `9.8726` edge `0.0061` maxDD `-0.056`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

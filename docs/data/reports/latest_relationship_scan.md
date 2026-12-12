# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T15:22:24.740788+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10126`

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

- `market_context_high->unknown_24h` score `890.3195` n `33` status `ready` deltaP `2.0833` edge `74.1794` maxDD `0.0`
- `market_context_high->unknown_4h` score `421.4385` n `33` status `ready` deltaP `3.3721` edge `35.1079` maxDD `-0.5073`
- `news_risk_high->unknown_1h` score `89.3499` n `45` status `ready` deltaP `5.1596` edge `7.4268` maxDD `-0.5632`
- `news_risk_high->crypto_major_24h` score `70.6848` n `45` status `ready` deltaP `48.0903` edge `5.5698` maxDD `0.0`
- `news_risk_high->crypto_alt_24h` score `51.5472` n `45` status `ready` deltaP `36.2847` edge `4.0537` maxDD `0.0`
- `market_context_high->equity_24h` score `27.4706` n `33` status `ready` deltaP `40.2778` edge `2.0207` maxDD `0.0`
- `news_risk_high->equity_24h` score `14.8568` n `45` status `ready` deltaP `33.6111` edge `1.0312` maxDD `-0.7099`
- `market_context_high->crypto_major_4h` score `14.8273` n `33` status `ready` deltaP `39.5187` edge `0.9999` maxDD `-1.5535`
- `news_risk_high->crypto_major_4h` score `10.9732` n `45` status `ready` deltaP `30.0237` edge `0.7532` maxDD `-2.1139`
- `market_context_high->crypto_alt_24h` score `10.1156` n `33` status `ready` deltaP `33.2544` edge `0.6283` maxDD `-0.2287`
- `news_risk_high->commodity_24h` score `8.7719` n `45` status `ready` deltaP `48.4375` edge `0.457` maxDD `-0.5806`
- `news_risk_high->metal_24h` score `8.407` n `45` status `ready` deltaP `58.3681` edge `0.3157` maxDD `-0.0059`
- `news_risk_high->crypto_alt_4h` score `5.9286` n `45` status `ready` deltaP `25.7961` edge `0.4017` maxDD `-3.0365`
- `news_risk_high->commodity_4h` score `5.1838` n `45` status `ready` deltaP `54.3089` edge `0.0827` maxDD `-0.0221`
- `news_risk_high->index_24h` score `4.7293` n `45` status `ready` deltaP `37.5347` edge `0.1487` maxDD `-0.0523`
- `market_context_high->crypto_alt_4h` score `4.5598` n `33` status `ready` deltaP `23.7759` edge `0.2722` maxDD `-2.0577`
- `market_context_high->crypto_major_1h` score `2.9241` n `40` status `ready` deltaP `14.6557` edge `0.1762` maxDD `-1.0848`
- `market_context_high->fx_24h` score `2.6926` n `33` status `ready` deltaP `32.8757` edge `0.0424` maxDD `-0.3081`
- `news_risk_high->fx_4h` score `2.5302` n `45` status `ready` deltaP `31.8529` edge `0.0166` maxDD `-0.1146`
- `news_risk_high->crypto_major_1h` score `2.4026` n `45` status `ready` deltaP `9.3779` edge `0.2661` maxDD `-8.2723`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

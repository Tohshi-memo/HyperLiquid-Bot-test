# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T09:07:36.836917+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9967`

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

- `market_context_high->unknown_24h` score `811.7615` n `33` status `ready` deltaP `2.0833` edge `67.6329` maxDD `0.0`
- `market_context_high->unknown_4h` score `389.0695` n `33` status `ready` deltaP `3.2197` edge `32.4115` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `69.329` n `46` status `ready` deltaP `48.4375` edge `5.4545` maxDD `0.0`
- `news_risk_high->unknown_1h` score `56.5356` n `46` status `ready` deltaP `4.4064` edge `4.6973` maxDD `-0.5632`
- `news_risk_high->crypto_alt_24h` score `49.5539` n `46` status `ready` deltaP `33.8542` edge `3.9038` maxDD `0.0`
- `market_context_high->equity_24h` score `27.3789` n `33` status `ready` deltaP `40.4514` edge `2.0119` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `15.6898` n `33` status `ready` deltaP `41.1955` edge `1.0606` maxDD `-1.5535`
- `news_risk_high->equity_24h` score `14.9687` n `46` status `ready` deltaP `33.9297` edge `1.0384` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `11.93` n `46` status `ready` deltaP `32.0387` edge `0.8195` maxDD `-2.1139`
- `news_risk_high->metal_24h` score `8.2733` n `46` status `ready` deltaP `57.0275` edge `0.3135` maxDD `-0.0059`
- `news_risk_high->commodity_24h` score `8.1496` n `46` status `ready` deltaP `44.754` edge `0.4297` maxDD `-0.5806`
- `market_context_high->crypto_alt_24h` score `7.5704` n `33` status `ready` deltaP `30.8239` edge `0.4324` maxDD `-0.2287`
- `news_risk_high->crypto_alt_4h` score `6.4609` n `46` status `ready` deltaP `25.6694` edge `0.4469` maxDD `-3.0365`
- `news_risk_high->commodity_4h` score `5.2418` n `46` status `ready` deltaP `54.7189` edge `0.0848` maxDD `-0.0221`
- `news_risk_high->index_24h` score `5.0159` n `46` status `ready` deltaP `40.1872` edge `0.1549` maxDD `-0.0523`
- `market_context_high->crypto_alt_4h` score `4.8686` n `33` status `ready` deltaP `23.1661` edge `0.302` maxDD `-2.0577`
- `market_context_high->crypto_major_1h` score `2.9255` n `33` status `ready` deltaP `9.8576` edge `0.2083` maxDD `-1.0848`
- `market_context_high->index_24h` score `2.5747` n `33` status `ready` deltaP `18.1187` edge `0.1325` maxDD `-0.432`
- `news_risk_high->fx_4h` score `2.4841` n `46` status `ready` deltaP `31.2765` edge `0.0166` maxDD `-0.1146`
- `news_risk_high->crypto_major_1h` score `2.2952` n `46` status `ready` deltaP `10.1211` edge `0.2522` maxDD `-8.2723`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

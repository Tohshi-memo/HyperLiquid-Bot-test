# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T08:52:27.615482+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9979`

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

- `market_context_high->unknown_24h` score `806.5547` n `33` status `ready` deltaP `2.0833` edge `67.199` maxDD `0.0`
- `market_context_high->unknown_4h` score `385.8055` n `33` status `ready` deltaP `3.2197` edge `32.1395` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `69.3945` n `46` status `ready` deltaP `48.6111` edge `5.4588` maxDD `0.0`
- `news_risk_high->unknown_1h` score `56.5536` n `46` status `ready` deltaP `4.5561` edge `4.6978` maxDD `-0.5632`
- `news_risk_high->crypto_alt_24h` score `49.5978` n `46` status `ready` deltaP `34.0278` edge `3.9063` maxDD `0.0`
- `market_context_high->equity_24h` score `27.4468` n `33` status `ready` deltaP `40.625` edge `2.0164` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `15.786` n `33` status `ready` deltaP `41.3479` edge `1.0676` maxDD `-1.5535`
- `news_risk_high->equity_24h` score `15.0366` n `46` status `ready` deltaP `34.1033` edge `1.0429` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `12.0262` n `46` status `ready` deltaP `32.1911` edge `0.8265` maxDD `-2.1139`
- `news_risk_high->metal_24h` score `8.2781` n `46` status `ready` deltaP `57.0275` edge `0.3139` maxDD `-0.0059`
- `news_risk_high->commodity_24h` score `8.1165` n `46` status `ready` deltaP `44.5803` edge `0.4281` maxDD `-0.5806`
- `market_context_high->crypto_alt_24h` score `7.6143` n `33` status `ready` deltaP `30.9975` edge `0.4349` maxDD `-0.2287`
- `news_risk_high->crypto_alt_4h` score `6.5173` n `46` status `ready` deltaP `25.6694` edge `0.4516` maxDD `-3.0365`
- `news_risk_high->commodity_4h` score `5.2406` n `46` status `ready` deltaP `54.7189` edge `0.0847` maxDD `-0.0221`
- `news_risk_high->index_24h` score `5.0382` n `46` status `ready` deltaP `40.3608` edge `0.1556` maxDD `-0.0523`
- `market_context_high->crypto_alt_4h` score `4.925` n `33` status `ready` deltaP `23.1661` edge `0.3067` maxDD `-2.0577`
- `market_context_high->crypto_major_1h` score `2.9663` n `33` status `ready` deltaP `10.0073` edge `0.2107` maxDD `-1.0848`
- `market_context_high->index_24h` score `2.597` n `33` status `ready` deltaP `18.2923` edge `0.1332` maxDD `-0.432`
- `news_risk_high->fx_4h` score `2.4841` n `46` status `ready` deltaP `31.2765` edge `0.0166` maxDD `-0.1146`
- `news_risk_high->crypto_major_1h` score `2.336` n `46` status `ready` deltaP `10.2708` edge `0.2546` maxDD `-8.2723`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

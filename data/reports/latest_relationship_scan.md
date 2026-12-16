# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T14:38:13.913319+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9093`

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

- `news_risk_high->unknown_4h` score `783.8057` n `39` status `ready` deltaP `2.9784` edge `65.3045` maxDD `-0.2437`
- `market_context_high->unknown_1h` score `196.7146` n `33` status `ready` deltaP `2.0641` edge `16.3983` maxDD `-0.534`
- `news_risk_high->unknown_24h` score `80.5671` n `39` status `ready` deltaP `-2.8312` edge `6.7425` maxDD `-0.1095`
- `news_risk_high->commodity_24h` score `4.6914` n `39` status `ready` deltaP `41.1592` edge `0.3533` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `3.0661` n `33` status `ready` deltaP `28.2662` edge `0.0901` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `2.001` n `39` status `ready` deltaP `23.6242` edge `0.0434` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `1.201` n `39` status `ready` deltaP `19.2308` edge `0.0065` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `1.1749` n `33` status `ready` deltaP `19.9601` edge `0.04` maxDD `-0.4615`
- `news_risk_high->commodity_4h` score `0.8065` n `39` status `ready` deltaP `14.9469` edge `0.0369` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.5038` n `39` status `ready` deltaP `11.9684` edge `0.0105` maxDD `-0.056`
- `market_context_high->equity_1h` score `0.2094` n `33` status `ready` deltaP `2.2637` edge `0.0415` maxDD `-0.798`
- `market_context_high->metal_1h` score `-0.2518` n `33` status `ready` deltaP `1.4788` edge `0.0109` maxDD `-0.243`
- `news_risk_high->crypto_major_4h` score `-0.38` n `39` status `ready` deltaP `12.8401` edge `0.0428` maxDD `-10.1694`
- `news_risk_high->commodity_1h` score `-0.4128` n `39` status `ready` deltaP `-5.681` edge `0.0077` maxDD `-0.1536`
- `market_context_high->index_1h` score `-0.5128` n `33` status `ready` deltaP `-2.0006` edge `0.003` maxDD `-0.0993`
- `news_risk_high->fx_1h` score `-0.6451` n `39` status `ready` deltaP `-6.7289` edge `0.0008` maxDD `-0.0917`
- `news_risk_high->index_1h` score `-0.6806` n `39` status `ready` deltaP `-1.3013` edge `-0.0001` maxDD `-0.1687`
- `market_context_high->crypto_major_1h` score `-0.7966` n `33` status `ready` deltaP `-0.9164` edge `0.0076` maxDD `-2.4297`
- `market_context_high->fx_1h` score `-1.0712` n `33` status `ready` deltaP `-5.3303` edge `-0.0077` maxDD `-0.3491`
- `news_risk_high->equity_1h` score `-1.604` n `39` status `ready` deltaP `-5.6618` edge `-0.0237` maxDD `-1.7778`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

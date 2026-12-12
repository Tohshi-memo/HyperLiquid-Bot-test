# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T16:37:28.321787+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10144`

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

- `market_context_high->unknown_24h` score `899.4923` n `33` status `ready` deltaP `2.0833` edge `74.9438` maxDD `0.0`
- `market_context_high->unknown_4h` score `421.9005` n `33` status `ready` deltaP `3.3721` edge `35.1464` maxDD `-0.5073`
- `news_risk_high->unknown_1h` score `83.0679` n `45` status `ready` deltaP `5.1596` edge `6.9033` maxDD `-0.5632`
- `news_risk_high->crypto_major_24h` score `71.4192` n `45` status `ready` deltaP `48.0903` edge `5.631` maxDD `0.0`
- `news_risk_high->crypto_alt_24h` score `52.3956` n `45` status `ready` deltaP `36.2847` edge `4.1244` maxDD `0.0`
- `market_context_high->equity_24h` score `27.6753` n `33` status `ready` deltaP `40.4514` edge `2.0366` maxDD `0.0`
- `news_risk_high->equity_24h` score `15.0615` n `45` status `ready` deltaP `33.7847` edge `1.0471` maxDD `-0.7099`
- `market_context_high->crypto_major_4h` score `14.9701` n `33` status `ready` deltaP `39.5187` edge `1.0118` maxDD `-1.5535`
- `news_risk_high->crypto_major_4h` score `11.116` n `45` status `ready` deltaP `30.0237` edge `0.7651` maxDD `-2.1139`
- `market_context_high->crypto_alt_24h` score `10.964` n `33` status `ready` deltaP `33.2544` edge `0.699` maxDD `-0.2287`
- `news_risk_high->commodity_24h` score `8.881` n `45` status `ready` deltaP `49.3056` edge `0.4603` maxDD `-0.5806`
- `news_risk_high->metal_24h` score `8.3926` n `45` status `ready` deltaP `58.3681` edge `0.3145` maxDD `-0.0059`
- `news_risk_high->crypto_alt_4h` score `6.0834` n `45` status `ready` deltaP `25.7961` edge `0.4146` maxDD `-3.0365`
- `news_risk_high->commodity_4h` score `5.1424` n `45` status `ready` deltaP `53.8516` edge `0.0823` maxDD `-0.0221`
- `news_risk_high->index_24h` score `4.7691` n `45` status `ready` deltaP `37.882` edge `0.1497` maxDD `-0.0523`
- `market_context_high->crypto_alt_4h` score `4.7146` n `33` status `ready` deltaP `23.7759` edge `0.2851` maxDD `-2.0577`
- `market_context_high->fx_24h` score `2.7705` n `33` status `ready` deltaP `33.7437` edge `0.0431` maxDD `-0.3081`
- `news_risk_high->fx_4h` score `2.5059` n `45` status `ready` deltaP `31.5481` edge `0.0166` maxDD `-0.1146`
- `news_risk_high->crypto_major_1h` score `2.4206` n `45` status `ready` deltaP `9.5276` edge `0.2666` maxDD `-8.2723`
- `market_context_high->index_24h` score `2.3317` n `33` status `ready` deltaP `15.8618` edge `0.1273` maxDD `-0.432`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

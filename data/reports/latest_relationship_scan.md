# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T06:52:36.748601+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `8267`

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

- `news_risk_high->unknown_4h` score `799.4461` n `46` status `ready` deltaP `10.399` edge `66.5584` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `292.4614` n `39` status `ready` deltaP `-2.8312` edge `24.4004` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `55.2259` n `46` status `ready` deltaP `8.0643` edge `4.5655` maxDD `-0.7014`
- `news_risk_high->commodity_24h` score `1.4279` n `39` status `ready` deltaP `30.5689` edge `0.0055` maxDD `-0.4321`
- `news_risk_high->fx_4h` score `1.2697` n `46` status `ready` deltaP `20.2545` edge `0.0054` maxDD `-0.1029`
- `news_risk_high->metal_1h` score `0.7579` n `46` status `ready` deltaP `12.8938` edge `0.0029` maxDD `-0.056`
- `news_risk_high->metal_4h` score `0.5074` n `46` status `ready` deltaP `10.5647` edge `0.0102` maxDD `-0.0677`
- `news_risk_high->commodity_4h` score `0.2886` n `46` status `ready` deltaP `11.9764` edge `-0.0097` maxDD `-0.3182`
- `market_context_high->commodity_1h` score `-0.2032` n `84` status `ready` deltaP `2.9726` edge `0.0092` maxDD `-0.3427`
- `market_context_high->commodity_4h` score `-0.3445` n `72` status `ready` deltaP `4.4885` edge `0.0247` maxDD `-0.333`
- `news_risk_high->fx_1h` score `-0.5837` n `46` status `ready` deltaP `-5.4738` edge `0.0003` maxDD `-0.0917`
- `market_context_high->fx_1h` score `-0.7681` n `84` status `ready` deltaP `-2.5235` edge `-0.0045` maxDD `-0.415`
- `market_context_high->crypto_alt_1h` score `-1.0161` n `84` status `ready` deltaP `2.6804` edge `-0.0458` maxDD `-4.8541`
- `market_context_high->metal_1h` score `-1.1601` n `84` status `ready` deltaP `-2.5307` edge `-0.0045` maxDD `-0.6911`
- `market_context_high->fx_4h` score `-1.3864` n `72` status `ready` deltaP `-0.8807` edge `-0.0045` maxDD `-0.413`
- `market_context_high->index_4h` score `-1.4401` n `72` status `ready` deltaP `-12.1782` edge `-0.0015` maxDD `-0.4881`
- `news_risk_high->index_1h` score `-1.5183` n `46` status `ready` deltaP `-10.7915` edge `-0.0064` maxDD `-0.1878`
- `market_context_high->index_1h` score `-1.5195` n `84` status `ready` deltaP `-10.4291` edge `-0.0066` maxDD `-0.3732`
- `news_risk_high->commodity_1h` score `-1.9658` n `46` status `ready` deltaP `-15.8162` edge `-0.0056` maxDD `-0.222`
- `news_risk_high->crypto_major_4h` score `-2.4019` n `46` status `ready` deltaP `5.6071` edge `-0.1682` maxDD `-10.1694`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

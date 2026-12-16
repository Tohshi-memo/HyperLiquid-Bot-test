# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T21:37:30.762679+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8988`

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

- `news_risk_high->unknown_4h` score `789.8672` n `39` status `ready` deltaP `4.1979` edge `65.8015` maxDD `-0.2439`
- `market_context_high->unknown_4h` score `237.0864` n `33` status `ready` deltaP `8.8599` edge `19.7044` maxDD `-0.1677`
- `market_context_high->unknown_1h` score `198.4748` n `33` status `ready` deltaP `3.112` edge `16.538` maxDD `-0.5344`
- `news_risk_high->unknown_24h` score `152.0506` n `39` status `ready` deltaP `-2.8312` edge `12.6995` maxDD `-0.1125`
- `news_risk_high->commodity_24h` score `4.4401` n `39` status `ready` deltaP `40.812` edge `0.3234` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.9942` n `33` status `ready` deltaP `27.9668` edge `0.0861` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `2.152` n `39` status `ready` deltaP `24.3864` edge `0.0509` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.4644` n `33` status `ready` deltaP `19.734` edge `0.0965` maxDD `-0.8915`
- `news_risk_high->fx_4h` score `1.2522` n `39` status `ready` deltaP `19.8406` edge `0.0067` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `1.0822` n `33` status `ready` deltaP `18.6128` edge `0.0371` maxDD `-0.4615`
- `market_context_high->metal_4h` score `1.0617` n `33` status `ready` deltaP `16.2279` edge `0.0573` maxDD `-0.6833`
- `news_risk_high->commodity_4h` score `0.5939` n `39` status `ready` deltaP `12.5079` edge `0.0259` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.475` n `39` status `ready` deltaP `11.2199` edge `0.0118` maxDD `-0.056`
- `market_context_high->fx_4h` score `0.1823` n `33` status `ready` deltaP `11.2159` edge `-0.0047` maxDD `-0.4031`
- `market_context_high->equity_1h` score `0.1178` n `33` status `ready` deltaP `1.5152` edge `0.0388` maxDD `-0.7933`
- `market_context_high->metal_1h` score `-0.2806` n `33` status `ready` deltaP `0.7303` edge `0.0122` maxDD `-0.243`
- `news_risk_high->crypto_major_4h` score `-0.3381` n `39` status `ready` deltaP `12.5352` edge `0.0502` maxDD `-10.1694`
- `market_context_high->equity_4h` score `-0.4147` n `33` status `ready` deltaP `-12.246` edge `0.1054` maxDD `-1.4873`
- `news_risk_high->commodity_1h` score `-0.5055` n `39` status `ready` deltaP `-7.0283` edge `0.0048` maxDD `-0.1536`
- `market_context_high->index_1h` score `-0.5728` n `33` status `ready` deltaP `-3.0485` edge `0.0023` maxDD `-0.0993`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

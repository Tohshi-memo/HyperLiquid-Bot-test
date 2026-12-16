# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T21:52:26.278798+00:00`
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

- `news_risk_high->unknown_4h` score `789.8168` n `39` status `ready` deltaP `4.1979` edge `65.7973` maxDD `-0.2439`
- `market_context_high->unknown_4h` score `237.036` n `33` status `ready` deltaP `8.8599` edge `19.7002` maxDD `-0.1677`
- `market_context_high->unknown_1h` score `198.542` n `33` status `ready` deltaP `3.112` edge `16.5436` maxDD `-0.5344`
- `news_risk_high->unknown_24h` score `163.5946` n `39` status `ready` deltaP `-2.8312` edge `13.6615` maxDD `-0.1125`
- `news_risk_high->commodity_24h` score `4.4292` n `39` status `ready` deltaP `40.812` edge `0.322` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `3.0181` n `33` status `ready` deltaP `28.1165` edge `0.0871` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `2.1206` n `39` status `ready` deltaP `24.2339` edge `0.0493` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.4503` n `33` status `ready` deltaP `19.5815` edge `0.0957` maxDD `-0.8915`
- `news_risk_high->fx_4h` score `1.24` n `39` status `ready` deltaP `19.6881` edge `0.0067` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `1.0815` n `33` status `ready` deltaP `18.6128` edge `0.037` maxDD `-0.4615`
- `market_context_high->metal_4h` score `1.0413` n `33` status `ready` deltaP `16.0754` edge `0.0557` maxDD `-0.6833`
- `news_risk_high->commodity_4h` score `0.5797` n `39` status `ready` deltaP `12.3554` edge `0.0251` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.475` n `39` status `ready` deltaP `11.2199` edge `0.0118` maxDD `-0.056`
- `market_context_high->fx_4h` score `0.1743` n `33` status `ready` deltaP `11.0634` edge `-0.0047` maxDD `-0.4031`
- `market_context_high->equity_1h` score `0.1322` n `33` status `ready` deltaP `1.5152` edge `0.04` maxDD `-0.7933`
- `market_context_high->metal_1h` score `-0.2806` n `33` status `ready` deltaP `0.7303` edge `0.0122` maxDD `-0.243`
- `news_risk_high->crypto_major_4h` score `-0.378` n `39` status `ready` deltaP `12.3828` edge `0.0461` maxDD `-10.1694`
- `market_context_high->equity_4h` score `-0.4593` n `33` status `ready` deltaP `-12.3984` edge `0.1007` maxDD `-1.4873`
- `news_risk_high->commodity_1h` score `-0.5063` n `39` status `ready` deltaP `-7.0283` edge `0.0047` maxDD `-0.1536`
- `market_context_high->index_1h` score `-0.5642` n `33` status `ready` deltaP `-2.8988` edge `0.0024` maxDD `-0.0993`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

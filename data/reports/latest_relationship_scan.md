# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T19:37:31.330204+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9200`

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

- `news_risk_high->unknown_4h` score `786.655` n `39` status `ready` deltaP `4.3504` edge `65.5328` maxDD `-0.2439`
- `market_context_high->unknown_4h` score `233.8742` n `33` status `ready` deltaP `9.0124` edge `19.4357` maxDD `-0.1677`
- `market_context_high->unknown_1h` score `197.3396` n `33` status `ready` deltaP `2.9623` edge `16.4444` maxDD `-0.5344`
- `news_risk_high->unknown_24h` score `108.2278` n `39` status `ready` deltaP `-2.8312` edge `9.0476` maxDD `-0.1125`
- `news_risk_high->commodity_24h` score `4.5158` n `39` status `ready` deltaP `40.812` edge `0.3331` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.9054` n `33` status `ready` deltaP `27.6674` edge `0.0807` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `2.209` n `39` status `ready` deltaP `24.8437` edge `0.0526` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.5164` n `33` status `ready` deltaP `20.3437` edge `0.0991` maxDD `-0.8915`
- `news_risk_high->fx_4h` score `1.229` n `39` status `ready` deltaP `19.5357` edge `0.0068` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `1.1072` n `33` status `ready` deltaP `19.0619` edge `0.0373` maxDD `-0.4615`
- `market_context_high->metal_4h` score `1.0987` n `33` status `ready` deltaP `16.6852` edge `0.059` maxDD `-0.6833`
- `news_risk_high->commodity_4h` score `0.6459` n `39` status `ready` deltaP `13.1176` edge `0.0285` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.4703` n `39` status `ready` deltaP `11.5193` edge `0.0092` maxDD `-0.056`
- `market_context_high->fx_4h` score `0.1672` n `33` status `ready` deltaP `10.911` edge `-0.0046` maxDD `-0.4031`
- `market_context_high->equity_1h` score `0.0506` n `33` status `ready` deltaP `1.5152` edge `0.0332` maxDD `-0.7933`
- `news_risk_high->crypto_major_4h` score `-0.2317` n `39` status `ready` deltaP `12.9925` edge `0.0608` maxDD `-10.1694`
- `market_context_high->metal_1h` score `-0.2853` n `33` status `ready` deltaP `1.0297` edge `0.0096` maxDD `-0.243`
- `market_context_high->equity_4h` score `-0.3302` n `33` status `ready` deltaP `-11.9411` edge `0.1142` maxDD `-1.4873`
- `news_risk_high->commodity_1h` score `-0.4806` n `39` status `ready` deltaP `-6.5792` edge `0.005` maxDD `-0.1536`
- `market_context_high->index_1h` score `-0.586` n `33` status `ready` deltaP `-3.1982` edge `0.0016` maxDD `-0.0993`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

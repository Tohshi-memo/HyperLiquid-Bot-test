# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T20:07:51.365771+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9224`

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

- `news_risk_high->unknown_4h` score `786.536` n `39` status `ready` deltaP `4.1979` edge `65.5239` maxDD `-0.2439`
- `market_context_high->unknown_4h` score `233.7552` n `33` status `ready` deltaP `8.8599` edge `19.4268` maxDD `-0.1677`
- `market_context_high->unknown_1h` score `198.2072` n `33` status `ready` deltaP `3.112` edge `16.5157` maxDD `-0.5344`
- `news_risk_high->unknown_24h` score `111.4042` n `39` status `ready` deltaP `-2.8312` edge `9.3123` maxDD `-0.1125`
- `news_risk_high->commodity_24h` score `4.4971` n `39` status `ready` deltaP `40.812` edge `0.3307` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.9294` n `33` status `ready` deltaP `27.8171` edge `0.0817` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `2.2234` n `39` status `ready` deltaP `24.8437` edge `0.0538` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.5038` n `33` status `ready` deltaP `20.1913` edge `0.0985` maxDD `-0.8915`
- `news_risk_high->fx_4h` score `1.2558` n `39` status `ready` deltaP `19.8406` edge `0.007` maxDD `-0.1029`
- `market_context_high->metal_4h` score `1.1081` n `33` status `ready` deltaP `16.6852` edge `0.0602` maxDD `-0.6833`
- `market_context_high->commodity_1h` score `1.0978` n `33` status `ready` deltaP `18.9122` edge `0.0371` maxDD `-0.4615`
- `news_risk_high->commodity_4h` score `0.6333` n `39` status `ready` deltaP `12.9652` edge `0.0279` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.4773` n `39` status `ready` deltaP `11.5193` edge `0.0101` maxDD `-0.056`
- `market_context_high->fx_4h` score `0.1846` n `33` status `ready` deltaP `11.2159` edge `-0.0044` maxDD `-0.4031`
- `market_context_high->equity_1h` score `0.0242` n `33` status `ready` deltaP `1.3655` edge `0.032` maxDD `-0.7933`
- `news_risk_high->crypto_major_4h` score `-0.2215` n `39` status `ready` deltaP `12.9925` edge `0.0621` maxDD `-10.1694`
- `market_context_high->metal_1h` score `-0.2782` n `33` status `ready` deltaP `1.0297` edge `0.0105` maxDD `-0.243`
- `market_context_high->equity_4h` score `-0.3271` n `33` status `ready` deltaP `-11.9411` edge `0.1146` maxDD `-1.4873`
- `news_risk_high->commodity_1h` score `-0.4899` n `39` status `ready` deltaP `-6.7289` edge `0.0048` maxDD `-0.1536`
- `market_context_high->index_1h` score `-0.5946` n `33` status `ready` deltaP `-3.3479` edge `0.0015` maxDD `-0.0993`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

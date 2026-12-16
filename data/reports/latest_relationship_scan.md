# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T19:22:38.243000+00:00`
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

- `news_risk_high->unknown_4h` score `786.7582` n `39` status `ready` deltaP `4.3504` edge `65.5414` maxDD `-0.2439`
- `market_context_high->unknown_4h` score `233.9774` n `33` status `ready` deltaP `9.0124` edge `19.4443` maxDD `-0.1677`
- `market_context_high->unknown_1h` score `197.0672` n `33` status `ready` deltaP `2.9623` edge `16.4217` maxDD `-0.5344`
- `news_risk_high->unknown_24h` score `106.6978` n `39` status `ready` deltaP `-2.8312` edge `8.9201` maxDD `-0.1125`
- `news_risk_high->commodity_24h` score `4.5236` n `39` status `ready` deltaP `40.812` edge `0.3341` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.9378` n `33` status `ready` deltaP `27.8171` edge `0.0824` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `2.1982` n `39` status `ready` deltaP `24.8437` edge `0.0517` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.5172` n `33` status `ready` deltaP `20.3437` edge `0.0992` maxDD `-0.8915`
- `news_risk_high->fx_4h` score `1.2144` n `39` status `ready` deltaP `19.3832` edge `0.0066` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `1.1079` n `33` status `ready` deltaP `19.0619` edge `0.0374` maxDD `-0.4615`
- `market_context_high->metal_4h` score `1.0917` n `33` status `ready` deltaP `16.6852` edge `0.0581` maxDD `-0.6833`
- `news_risk_high->commodity_4h` score `0.6467` n `39` status `ready` deltaP `13.1176` edge `0.0286` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.4711` n `39` status `ready` deltaP `11.5193` edge `0.0093` maxDD `-0.056`
- `market_context_high->fx_4h` score `0.1577` n `33` status `ready` deltaP `10.7585` edge `-0.0048` maxDD `-0.4031`
- `market_context_high->equity_1h` score `0.0902` n `33` status `ready` deltaP `1.6649` edge `0.0355` maxDD `-0.7933`
- `news_risk_high->crypto_major_4h` score `-0.2371` n `39` status `ready` deltaP `12.9925` edge `0.0601` maxDD `-10.1694`
- `market_context_high->metal_1h` score `-0.2845` n `33` status `ready` deltaP `1.0297` edge `0.0097` maxDD `-0.243`
- `market_context_high->equity_4h` score `-0.3403` n `33` status `ready` deltaP `-11.9411` edge `0.1129` maxDD `-1.4873`
- `news_risk_high->commodity_1h` score `-0.4798` n `39` status `ready` deltaP `-6.5792` edge `0.0051` maxDD `-0.1536`
- `market_context_high->index_1h` score `-0.5767` n `33` status `ready` deltaP `-3.0485` edge `0.0018` maxDD `-0.0993`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

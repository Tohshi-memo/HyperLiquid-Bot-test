# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T20:22:23.803973+00:00`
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

- `news_risk_high->unknown_4h` score `788.0192` n `39` status `ready` deltaP `4.1979` edge `65.6475` maxDD `-0.2439`
- `market_context_high->unknown_4h` score `235.2384` n `33` status `ready` deltaP `8.8599` edge `19.5504` maxDD `-0.1677`
- `market_context_high->unknown_1h` score `198.2168` n `33` status `ready` deltaP `3.112` edge `16.5165` maxDD `-0.5344`
- `news_risk_high->unknown_24h` score `113.9182` n `39` status `ready` deltaP `-2.8312` edge `9.5218` maxDD `-0.1125`
- `news_risk_high->commodity_24h` score `4.4877` n `39` status `ready` deltaP `40.812` edge `0.3295` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.9306` n `33` status `ready` deltaP `27.8171` edge `0.0818` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `2.221` n `39` status `ready` deltaP `24.8437` edge `0.0536` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.5023` n `33` status `ready` deltaP `20.1913` edge `0.0983` maxDD `-0.8915`
- `news_risk_high->fx_4h` score `1.268` n `39` status `ready` deltaP `19.993` edge `0.007` maxDD `-0.1029`
- `market_context_high->metal_4h` score `1.1065` n `33` status `ready` deltaP `16.6852` edge `0.06` maxDD `-0.6833`
- `market_context_high->commodity_1h` score `1.0893` n `33` status `ready` deltaP `18.7625` edge `0.037` maxDD `-0.4615`
- `news_risk_high->commodity_4h` score `0.6317` n `39` status `ready` deltaP `12.9652` edge `0.0277` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.4812` n `39` status `ready` deltaP `11.5193` edge `0.0106` maxDD `-0.056`
- `market_context_high->fx_4h` score `0.1925` n `33` status `ready` deltaP `11.3683` edge `-0.0044` maxDD `-0.4031`
- `market_context_high->equity_1h` score `0.023` n `33` status `ready` deltaP `1.3655` edge `0.0319` maxDD `-0.7933`
- `news_risk_high->crypto_major_4h` score `-0.2363` n `39` status `ready` deltaP `12.9925` edge `0.0602` maxDD `-10.1694`
- `market_context_high->metal_1h` score `-0.2743` n `33` status `ready` deltaP `1.0297` edge `0.011` maxDD `-0.243`
- `market_context_high->equity_4h` score `-0.338` n `33` status `ready` deltaP `-11.9411` edge `0.1132` maxDD `-1.4873`
- `news_risk_high->commodity_1h` score `-0.4985` n `39` status `ready` deltaP `-6.8786` edge `0.0047` maxDD `-0.1536`
- `market_context_high->index_1h` score `-0.5938` n `33` status `ready` deltaP `-3.3479` edge `0.0016` maxDD `-0.0993`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

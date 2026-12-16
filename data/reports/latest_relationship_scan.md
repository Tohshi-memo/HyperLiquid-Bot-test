# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T19:52:50.060059+00:00`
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

- `news_risk_high->unknown_4h` score `786.614` n `39` status `ready` deltaP `4.1979` edge `65.5304` maxDD `-0.2439`
- `market_context_high->unknown_4h` score `233.8332` n `33` status `ready` deltaP `8.8599` edge `19.4333` maxDD `-0.1677`
- `market_context_high->unknown_1h` score `197.4752` n `33` status `ready` deltaP `3.112` edge `16.4547` maxDD `-0.5344`
- `news_risk_high->unknown_24h` score `109.777` n `39` status `ready` deltaP `-2.8312` edge `9.1767` maxDD `-0.1125`
- `news_risk_high->commodity_24h` score `4.5064` n `39` status `ready` deltaP `40.812` edge `0.3319` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.9066` n `33` status `ready` deltaP `27.6674` edge `0.0808` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `2.2198` n `39` status `ready` deltaP `24.8437` edge `0.0535` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.5149` n `33` status `ready` deltaP `20.3437` edge `0.0989` maxDD `-0.8915`
- `news_risk_high->fx_4h` score `1.2424` n `39` status `ready` deltaP `19.6881` edge `0.0069` maxDD `-0.1029`
- `market_context_high->metal_4h` score `1.1057` n `33` status `ready` deltaP `16.6852` edge `0.0599` maxDD `-0.6833`
- `market_context_high->commodity_1h` score `1.0978` n `33` status `ready` deltaP `18.9122` edge `0.0371` maxDD `-0.4615`
- `news_risk_high->commodity_4h` score `0.6443` n `39` status `ready` deltaP `13.1176` edge `0.0283` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.4719` n `39` status `ready` deltaP `11.5193` edge `0.0094` maxDD `-0.056`
- `market_context_high->fx_4h` score `0.1759` n `33` status `ready` deltaP `11.0634` edge `-0.0045` maxDD `-0.4031`
- `market_context_high->equity_1h` score `0.0242` n `33` status `ready` deltaP `1.3655` edge `0.032` maxDD `-0.7933`
- `news_risk_high->crypto_major_4h` score `-0.2239` n `39` status `ready` deltaP `12.9925` edge `0.0618` maxDD `-10.1694`
- `market_context_high->metal_1h` score `-0.2837` n `33` status `ready` deltaP `1.0297` edge `0.0098` maxDD `-0.243`
- `market_context_high->equity_4h` score `-0.3232` n `33` status `ready` deltaP `-11.9411` edge `0.1151` maxDD `-1.4873`
- `news_risk_high->commodity_1h` score `-0.4899` n `39` status `ready` deltaP `-6.7289` edge `0.0048` maxDD `-0.1536`
- `market_context_high->index_1h` score `-0.5946` n `33` status `ready` deltaP `-3.3479` edge `0.0015` maxDD `-0.0993`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

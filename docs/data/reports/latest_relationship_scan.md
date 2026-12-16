# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T21:22:26.279549+00:00`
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

- `news_risk_high->unknown_4h` score `789.9236` n `39` status `ready` deltaP `4.1979` edge `65.8062` maxDD `-0.2439`
- `market_context_high->unknown_4h` score `237.1428` n `33` status `ready` deltaP `8.8599` edge `19.7091` maxDD `-0.1677`
- `market_context_high->unknown_1h` score `198.4676` n `33` status `ready` deltaP `3.112` edge `16.5374` maxDD `-0.5344`
- `news_risk_high->unknown_24h` score `140.5678` n `39` status `ready` deltaP `-2.8312` edge `11.7426` maxDD `-0.1125`
- `news_risk_high->commodity_24h` score `4.451` n `39` status `ready` deltaP `40.812` edge `0.3248` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.9726` n `33` status `ready` deltaP `27.8171` edge `0.0853` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `2.181` n `39` status `ready` deltaP `24.5388` edge `0.0523` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.4771` n `33` status `ready` deltaP `19.8864` edge `0.0971` maxDD `-0.8915`
- `news_risk_high->fx_4h` score `1.2656` n `39` status `ready` deltaP `19.993` edge `0.0068` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `1.083` n `33` status `ready` deltaP `18.6128` edge `0.0372` maxDD `-0.4615`
- `market_context_high->metal_4h` score `1.0805` n `33` status `ready` deltaP `16.3803` edge `0.0587` maxDD `-0.6833`
- `news_risk_high->commodity_4h` score `0.6065` n `39` status `ready` deltaP `12.6603` edge `0.0265` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.4758` n `39` status `ready` deltaP `11.2199` edge `0.0119` maxDD `-0.056`
- `market_context_high->fx_4h` score `0.191` n `33` status `ready` deltaP `11.3683` edge `-0.0046` maxDD `-0.4031`
- `market_context_high->equity_1h` score `0.0986` n `33` status `ready` deltaP `1.3655` edge `0.0382` maxDD `-0.7933`
- `market_context_high->metal_1h` score `-0.2798` n `33` status `ready` deltaP `0.7303` edge `0.0123` maxDD `-0.243`
- `news_risk_high->crypto_major_4h` score `-0.3037` n `39` status `ready` deltaP `12.6877` edge `0.0536` maxDD `-10.1694`
- `market_context_high->equity_4h` score `-0.3732` n `33` status `ready` deltaP `-12.0935` edge `0.1097` maxDD `-1.4873`
- `news_risk_high->commodity_1h` score `-0.5047` n `39` status `ready` deltaP `-7.0283` edge `0.0049` maxDD `-0.1536`
- `market_context_high->index_1h` score `-0.5813` n `33` status `ready` deltaP `-3.1982` edge `0.0022` maxDD `-0.0993`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T15:52:25.415696+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9095`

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

- `news_risk_high->unknown_4h` score `784.0711` n `39` status `ready` deltaP `3.1309` edge `65.3256` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `279.8575` n `31` status `ready` deltaP `10.8232` edge `23.2493` maxDD `0.0`
- `market_context_high->unknown_1h` score `196.8453` n `33` status `ready` deltaP `2.6629` edge `16.4052` maxDD `-0.534`
- `news_risk_high->unknown_24h` score `84.8319` n `39` status `ready` deltaP `-2.8312` edge `7.0979` maxDD `-0.1095`
- `news_risk_high->commodity_24h` score `4.6492` n `39` status `ready` deltaP `40.812` edge `0.3502` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `3.1321` n `33` status `ready` deltaP `28.4159` edge `0.0946` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `1.9684` n `39` status `ready` deltaP `23.4717` edge `0.0417` maxDD `-0.0649`
- `market_context_high->metal_4h` score `1.3779` n `31` status `ready` deltaP `19.4187` edge `0.0688` maxDD `-0.0615`
- `market_context_high->commodity_4h` score `1.3555` n `31` status `ready` deltaP `19.0647` edge `0.087` maxDD `-0.8915`
- `news_risk_high->fx_4h` score `1.1852` n `39` status `ready` deltaP `19.0784` edge `0.0062` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `1.1554` n `33` status `ready` deltaP `19.8104` edge `0.0385` maxDD `-0.4615`
- `news_risk_high->commodity_4h` score `0.7334` n `39` status `ready` deltaP `14.1847` edge `0.0326` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.524` n `39` status `ready` deltaP `12.2678` edge `0.0111` maxDD `-0.056`
- `market_context_high->equity_1h` score `0.2945` n `33` status `ready` deltaP `2.7128` edge `0.0456` maxDD `-0.798`
- `market_context_high->fx_4h` score `-0.0028` n `31` status `ready` deltaP `7.9121` edge `-0.0064` maxDD `-0.4031`
- `market_context_high->equity_4h` score `-0.1521` n `31` status `ready` deltaP `-10.7051` edge `0.1289` maxDD `-1.4961`
- `market_context_high->metal_1h` score `-0.2315` n `33` status `ready` deltaP `1.7782` edge `0.0115` maxDD `-0.243`
- `news_risk_high->crypto_major_4h` score `-0.3604` n `39` status `ready` deltaP `12.9925` edge `0.0443` maxDD `-10.1694`
- `news_risk_high->commodity_1h` score `-0.4323` n `39` status `ready` deltaP `-5.8307` edge `0.0062` maxDD `-0.1536`
- `market_context_high->index_1h` score `-0.5027` n `33` status `ready` deltaP `-1.8509` edge `0.0033` maxDD `-0.0993`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

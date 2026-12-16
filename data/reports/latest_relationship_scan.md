# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T16:22:40.892729+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9119`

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

- `news_risk_high->unknown_4h` score `785.4355` n `39` status `ready` deltaP `3.1309` edge `65.4393` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `256.6507` n `32` status `ready` deltaP `10.8232` edge `21.3154` maxDD `0.0`
- `market_context_high->unknown_1h` score `196.6269` n `33` status `ready` deltaP `2.6629` edge `16.387` maxDD `-0.534`
- `news_risk_high->unknown_24h` score `87.8787` n `39` status `ready` deltaP `-2.8312` edge `7.3518` maxDD `-0.1095`
- `news_risk_high->commodity_24h` score `4.6336` n `39` status `ready` deltaP `40.812` edge `0.3482` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `3.1321` n `33` status `ready` deltaP `28.4159` edge `0.0946` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `1.9866` n `39` status `ready` deltaP `23.6242` edge `0.0422` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.487` n `32` status `ready` deltaP `20.122` edge `0.0968` maxDD `-0.8915`
- `market_context_high->metal_4h` score `1.1634` n `32` status `ready` deltaP `17.4543` edge `0.0584` maxDD `-0.3818`
- `news_risk_high->fx_4h` score `1.1596` n `39` status `ready` deltaP `18.7735` edge `0.0061` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `1.1375` n `33` status `ready` deltaP `19.511` edge `0.0382` maxDD `-0.4615`
- `news_risk_high->commodity_4h` score `0.7184` n `39` status `ready` deltaP `14.0323` edge `0.0317` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.5264` n `39` status `ready` deltaP `12.2678` edge `0.0114` maxDD `-0.056`
- `market_context_high->equity_1h` score `0.3125` n `33` status `ready` deltaP `2.7128` edge `0.0471` maxDD `-0.798`
- `market_context_high->fx_4h` score `0.0542` n `32` status `ready` deltaP `8.9177` edge `-0.0058` maxDD `-0.4031`
- `market_context_high->metal_1h` score `-0.2292` n `33` status `ready` deltaP `1.7782` edge `0.0118` maxDD `-0.243`
- `news_risk_high->crypto_major_4h` score `-0.3463` n `39` status `ready` deltaP `12.9925` edge `0.0461` maxDD `-10.1694`
- `market_context_high->equity_4h` score `-0.3806` n `32` status `ready` deltaP `-11.814` edge `0.107` maxDD `-1.4961`
- `news_risk_high->commodity_1h` score `-0.4502` n `39` status `ready` deltaP `-6.1301` edge `0.0059` maxDD `-0.1536`
- `market_context_high->index_1h` score `-0.5027` n `33` status `ready` deltaP `-1.8509` edge `0.0033` maxDD `-0.0993`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

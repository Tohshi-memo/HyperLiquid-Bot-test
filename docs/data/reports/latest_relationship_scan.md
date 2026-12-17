# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T01:07:33.480278+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8966`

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

- `news_risk_high->unknown_4h` score `790.6424` n `39` status `ready` deltaP `4.1979` edge `65.8661` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `317.9602` n `39` status `ready` deltaP `-2.8312` edge `26.5253` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `237.8616` n `33` status `ready` deltaP `8.8599` edge `19.769` maxDD `-0.1677`
- `market_context_high->unknown_1h` score `196.4` n `33` status `ready` deltaP `3.2617` edge `16.3641` maxDD `-0.5344`
- `news_risk_high->commodity_24h` score `4.1947` n `39` status `ready` deltaP `39.4231` edge `0.3012` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.8742` n `33` status `ready` deltaP `27.5177` edge `0.0791` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `1.7868` n `39` status `ready` deltaP `22.2522` edge `0.0347` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.302` n `33` status `ready` deltaP `17.5998` edge `0.0899` maxDD `-0.8915`
- `news_risk_high->fx_4h` score `1.1778` n `39` status `ready` deltaP `18.9259` edge `0.0066` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `1.062` n `33` status `ready` deltaP `18.4631` edge `0.0355` maxDD `-0.4615`
- `market_context_high->metal_4h` score `0.8243` n `33` status `ready` deltaP `14.0937` edge `0.0411` maxDD `-0.6833`
- `news_risk_high->commodity_4h` score `0.4314` n `39` status `ready` deltaP `10.3737` edge `0.0193` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.3792` n `39` status `ready` deltaP `10.0223` edge `0.0075` maxDD `-0.056`
- `market_context_high->fx_4h` score `0.1339` n `33` status `ready` deltaP `10.3012` edge `-0.0048` maxDD `-0.4031`
- `market_context_high->equity_1h` score `-0.0297` n `33` status `ready` deltaP `0.9164` edge `0.0305` maxDD `-0.7933`
- `market_context_high->metal_1h` score `-0.3764` n `33` status `ready` deltaP `-0.4673` edge `0.0079` maxDD `-0.243`
- `news_risk_high->commodity_1h` score `-0.5258` n `39` status `ready` deltaP `-7.178` edge `0.0032` maxDD `-0.1536`
- `market_context_high->index_1h` score `-0.6109` n `33` status `ready` deltaP `-3.6473` edge `0.0014` maxDD `-0.0993`
- `news_risk_high->fx_1h` score `-0.621` n `39` status `ready` deltaP `-6.2798` edge `0.0009` maxDD `-0.0917`
- `news_risk_high->index_1h` score `-0.8315` n `39` status `ready` deltaP `-2.948` edge `-0.0017` maxDD `-0.1687`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

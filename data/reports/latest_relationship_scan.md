# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T00:37:27.510782+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8940`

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

- `news_risk_high->unknown_4h` score `790.7312` n `39` status `ready` deltaP `4.1979` edge `65.8735` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `294.0214` n `39` status `ready` deltaP `-2.8312` edge `24.5304` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `237.9504` n `33` status `ready` deltaP `8.8599` edge `19.7764` maxDD `-0.1677`
- `market_context_high->unknown_1h` score `196.2944` n `33` status `ready` deltaP `3.2617` edge `16.3553` maxDD `-0.5344`
- `news_risk_high->commodity_24h` score `4.2401` n `39` status `ready` deltaP `39.7703` edge `0.3047` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.921` n `33` status `ready` deltaP `27.6674` edge `0.082` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `1.8268` n `39` status `ready` deltaP `22.5571` edge `0.036` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.3233` n `33` status `ready` deltaP `17.9047` edge `0.0906` maxDD `-0.8915`
- `news_risk_high->fx_4h` score `1.1522` n `39` status `ready` deltaP `18.621` edge `0.0065` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `1.076` n `33` status `ready` deltaP `18.6128` edge `0.0363` maxDD `-0.4615`
- `market_context_high->metal_4h` score `0.8503` n `33` status `ready` deltaP `14.3986` edge `0.0424` maxDD `-0.6833`
- `news_risk_high->commodity_4h` score `0.4528` n `39` status `ready` deltaP `10.6786` edge `0.02` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.4018` n `39` status `ready` deltaP `10.172` edge `0.0094` maxDD `-0.056`
- `market_context_high->fx_4h` score `0.1173` n `33` status `ready` deltaP `9.9963` edge `-0.0049` maxDD `-0.4031`
- `market_context_high->equity_1h` score `0.0567` n `33` status `ready` deltaP `1.0661` edge `0.0367` maxDD `-0.7933`
- `market_context_high->metal_1h` score `-0.3538` n `33` status `ready` deltaP `-0.3176` edge `0.0098` maxDD `-0.243`
- `news_risk_high->commodity_1h` score `-0.5117` n `39` status `ready` deltaP `-7.0283` edge `0.004` maxDD `-0.1536`
- `market_context_high->index_1h` score `-0.5992` n `33` status `ready` deltaP `-3.4976` edge `0.0019` maxDD `-0.0993`
- `news_risk_high->fx_1h` score `-0.6295` n `39` status `ready` deltaP `-6.4295` edge `0.0008` maxDD `-0.0917`
- `news_risk_high->crypto_major_4h` score `-0.7803` n `39` status `ready` deltaP `10.706` edge `0.0057` maxDD `-10.1694`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

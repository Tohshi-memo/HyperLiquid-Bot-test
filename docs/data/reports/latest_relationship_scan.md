# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-25T21:07:29.756480+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `11892`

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

- `news_risk_high->unknown_1h` score `24.6888` n `39` status `ready` deltaP `-4.514` edge `2.1151` maxDD `-1.2083`
- `news_risk_high->crypto_major_4h` score `4.3881` n `39` status `ready` deltaP `27.1733` edge `0.2425` maxDD `-2.9719`
- `news_risk_high->crypto_alt_4h` score `2.9763` n `39` status `ready` deltaP `18.7735` edge `0.1953` maxDD `-3.461`
- `news_risk_high->metal_4h` score `1.8619` n `39` status `ready` deltaP `26.7159` edge `0.0067` maxDD `-0.0384`
- `news_risk_high->commodity_4h` score `1.8065` n `39` status `ready` deltaP `22.4867` edge `0.0369` maxDD `-0.2346`
- `news_risk_high->metal_1h` score `0.8065` n `39` status `ready` deltaP `13.2236` edge `0.0004` maxDD `-0.0414`
- `news_risk_high->crypto_alt_1h` score `0.5672` n `39` status `ready` deltaP `10.6403` edge `0.0522` maxDD `-1.3663`
- `news_risk_high->crypto_major_1h` score `0.4924` n `39` status `ready` deltaP `11.2583` edge `0.0509` maxDD `-2.3599`
- `news_risk_high->fx_4h` score `0.4854` n `39` status `ready` deltaP `18.0387` edge `-0.0001` maxDD `-0.3012`
- `market_context_high->metal_24h` score `0.4062` n `140` status `ready` deltaP `12.3818` edge `0.0591` maxDD `-3.6233`
- `news_risk_high->fx_1h` score `0.3478` n `39` status `ready` deltaP `10.4714` edge `0.0006` maxDD `-0.0655`
- `market_context_high->metal_1h` score `-0.384` n `140` status `ready` deltaP `3.6998` edge `0.0048` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.4257` n `140` status `ready` deltaP `2.5449` edge `0.0008` maxDD `-0.7879`
- `market_context_high->fx_1h` score `-0.5203` n `140` status `ready` deltaP `1.497` edge `-0.0022` maxDD `-0.4246`
- `market_context_high->commodity_4h` score `-0.5535` n `140` status `ready` deltaP `9.0984` edge `-0.0007` maxDD `-2.8067`
- `market_context_high->index_24h` score `-0.621` n `140` status `ready` deltaP `6.9299` edge `0.0263` maxDD `-1.5022`
- `market_context_high->index_4h` score `-0.943` n `140` status `ready` deltaP `-3.21` edge `0.0082` maxDD `-0.9491`
- `market_context_high->commodity_1h` score `-1.0057` n `140` status `ready` deltaP `-1.9034` edge `-0.0097` maxDD `-2.19`
- `market_context_high->metal_4h` score `-1.081` n `140` status `ready` deltaP `-1.764` edge `0.0065` maxDD `-2.3332`
- `news_risk_high->commodity_1h` score `-1.4263` n `39` status `ready` deltaP `-8.8631` edge `-0.0056` maxDD `-0.334`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T14:37:30.915385+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12562`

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

- `news_risk_high->unknown_24h` score `1087.8426` n `32` status `ready` deltaP `9.5321` edge `90.59` maxDD `0.0`
- `news_risk_high->unknown_1h` score `20.825` n `74` status `ready` deltaP `-3.6575` edge `1.7874` maxDD `-1.2083`
- `news_risk_high->commodity_24h` score `4.4533` n `32` status `ready` deltaP `41.4103` edge `0.1073` maxDD `-0.3143`
- `news_risk_high->metal_24h` score `3.2891` n `32` status `ready` deltaP `43.1542` edge `-0.0136` maxDD `0.0`
- `news_risk_high->fx_24h` score `2.6075` n `32` status `ready` deltaP `32.8964` edge `0.0233` maxDD `-0.0254`
- `news_risk_high->metal_4h` score `0.7378` n `68` status `ready` deltaP `20.7317` edge `-0.0004` maxDD `-0.4576`
- `news_risk_high->fx_1h` score `0.5766` n `74` status `ready` deltaP `10.8108` edge `0.0018` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.2843` n `68` status `ready` deltaP `13.6926` edge `0.0031` maxDD `-0.3012`
- `news_risk_high->metal_1h` score `0.1749` n `74` status `ready` deltaP `7.218` edge `-0.0021` maxDD `-0.221`
- `market_context_high->metal_24h` score `-0.1314` n `134` status `ready` deltaP `5.8408` edge `0.0579` maxDD `-3.6233`
- `market_context_high->index_24h` score `-0.135` n `134` status `ready` deltaP `12.1899` edge `0.0305` maxDD `-1.3263`
- `news_risk_high->index_1h` score `-0.2383` n `74` status `ready` deltaP `-0.3075` edge `-0.0013` maxDD `-0.1763`
- `market_context_high->metal_1h` score `-0.2874` n `134` status `ready` deltaP `5.3624` edge `0.0061` maxDD `-0.9622`
- `news_risk_high->crypto_alt_1h` score `-0.2991` n `74` status `ready` deltaP `4.6529` edge `0.0292` maxDD `-3.8849`
- `market_context_high->index_1h` score `-0.5103` n `134` status `ready` deltaP `0.9027` edge `0.0008` maxDD `-0.7793`
- `market_context_high->commodity_4h` score `-0.5841` n `134` status `ready` deltaP `8.7049` edge `-0.002` maxDD `-2.8067`
- `news_risk_high->crypto_major_1h` score `-0.6722` n `74` status `ready` deltaP `1.8086` edge `-0.0032` maxDD `-5.2699`
- `market_context_high->fx_1h` score `-0.701` n `134` status `ready` deltaP `-0.7463` edge `-0.0023` maxDD `-0.4246`
- `market_context_high->equity_24h` score `-0.7818` n `134` status `ready` deltaP `8.0835` edge `0.3263` maxDD `-20.7675`
- `market_context_high->index_4h` score `-0.8502` n `134` status `ready` deltaP `-1.6449` edge `0.0092` maxDD `-0.9123`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T09:22:35.792025+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9229`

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

- `market_context_high->unknown_24h` score `881.0968` n `48` status `ready` deltaP `3.125` edge `73.4039` maxDD `0.0`
- `news_risk_high->unknown_4h` score `760.6704` n `39` status `ready` deltaP `0.6918` edge `63.3918` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `396.1367` n `48` status `ready` deltaP `8.3841` edge `32.9555` maxDD `0.0`
- `market_context_high->unknown_1h` score `107.1253` n `48` status `ready` deltaP `2.7695` edge `8.9157` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `13.5887` n `48` status `ready` deltaP `26.9097` edge `1.019` maxDD `-2.2802`
- `market_context_high->equity_24h` score `7.4508` n `48` status `ready` deltaP `23.9583` edge `0.8813` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `6.9291` n `48` status `ready` deltaP `19.0972` edge `0.8393` maxDD `-4.5951`
- `market_context_high->fx_4h` score `2.3818` n `48` status `ready` deltaP `29.2174` edge `0.025` maxDD `-0.0372`
- `market_context_high->metal_4h` score `2.1458` n `48` status `ready` deltaP `19.5122` edge `0.071` maxDD `-0.1143`
- `market_context_high->metal_24h` score `1.9505` n `48` status `ready` deltaP `23.0902` edge `0.1504` maxDD `-1.6753`
- `market_context_high->index_24h` score `1.934` n `48` status `ready` deltaP `26.5625` edge `0.0954` maxDD `-0.2963`
- `news_risk_high->metal_4h` score `1.7872` n `39` status `ready` deltaP `22.5571` edge `0.0327` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `1.3908` n `48` status `ready` deltaP `14.0095` edge `0.0651` maxDD `-2.0741`
- `news_risk_high->commodity_4h` score `0.9865` n `39` status `ready` deltaP `16.6237` edge `0.0488` maxDD `-0.3182`
- `market_context_high->fx_24h` score `0.9848` n `48` status `ready` deltaP `15.2778` edge `0.0174` maxDD `-0.3081`
- `news_risk_high->fx_4h` score `0.8382` n `39` status `ready` deltaP `15.1149` edge `0.0037` maxDD `-0.1029`
- `market_context_high->crypto_alt_4h` score `0.8156` n `48` status `ready` deltaP `6.0467` edge `0.1141` maxDD `-3.5821`
- `market_context_high->crypto_major_4h` score `0.7` n `48` status `ready` deltaP `1.1179` edge `0.3478` maxDD `-13.5743`
- `market_context_high->fx_1h` score `0.6431` n `48` status `ready` deltaP `15.0324` edge `0.004` maxDD `-0.0747`
- `market_context_high->crypto_major_1h` score `0.589` n `48` status `ready` deltaP `5.2021` edge `0.1087` maxDD `-2.4297`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

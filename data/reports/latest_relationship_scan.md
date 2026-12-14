# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T09:07:26.608347+00:00`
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

- `market_context_high->unknown_24h` score `880.834` n `48` status `ready` deltaP `3.125` edge `73.382` maxDD `0.0`
- `news_risk_high->unknown_4h` score `764.1552` n `39` status `ready` deltaP `0.6918` edge `63.6822` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `399.6215` n `48` status `ready` deltaP `8.3841` edge `33.2459` maxDD `0.0`
- `market_context_high->unknown_1h` score `110.3581` n `48` status `ready` deltaP `2.7695` edge `9.1851` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `13.5449` n `48` status `ready` deltaP `26.7361` edge `1.0165` maxDD `-2.2802`
- `market_context_high->equity_24h` score `7.3942` n `48` status `ready` deltaP `23.7847` edge `0.8752` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `6.947` n `48` status `ready` deltaP `19.0972` edge `0.8416` maxDD `-4.5951`
- `market_context_high->fx_4h` score `2.3952` n `48` status `ready` deltaP `29.3699` edge `0.0251` maxDD `-0.0372`
- `market_context_high->metal_4h` score `2.1494` n `48` status `ready` deltaP `19.5122` edge `0.0713` maxDD `-0.1143`
- `market_context_high->metal_24h` score `1.9473` n `48` status `ready` deltaP `23.0902` edge `0.15` maxDD `-1.6753`
- `market_context_high->index_24h` score `1.9242` n `48` status `ready` deltaP `26.3889` edge `0.0953` maxDD `-0.2963`
- `news_risk_high->metal_4h` score `1.7908` n `39` status `ready` deltaP `22.5571` edge `0.033` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `1.386` n `48` status `ready` deltaP `14.0095` edge `0.0647` maxDD `-2.0741`
- `news_risk_high->commodity_4h` score `0.9912` n `39` status `ready` deltaP `16.6237` edge `0.0494` maxDD `-0.3182`
- `market_context_high->fx_24h` score `0.9824` n `48` status `ready` deltaP `15.2778` edge `0.0172` maxDD `-0.3081`
- `news_risk_high->fx_4h` score `0.8516` n `39` status `ready` deltaP `15.2674` edge `0.0038` maxDD `-0.1029`
- `market_context_high->crypto_alt_4h` score `0.8348` n `48` status `ready` deltaP `6.0467` edge `0.1157` maxDD `-3.5821`
- `market_context_high->crypto_major_4h` score `0.7249` n `48` status `ready` deltaP `1.1179` edge `0.351` maxDD `-13.5743`
- `market_context_high->fx_1h` score `0.6517` n `48` status `ready` deltaP `15.1821` edge `0.0041` maxDD `-0.0747`
- `market_context_high->crypto_major_1h` score `0.5851` n `48` status `ready` deltaP `5.2021` edge `0.1082` maxDD `-2.4297`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

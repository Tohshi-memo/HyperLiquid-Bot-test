# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T20:07:33.372059+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9121`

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

- `market_context_high->unknown_24h` score `958.395` n `33` status `ready` deltaP `3.4722` edge `79.8431` maxDD `0.0`
- `news_risk_high->unknown_4h` score `878.775` n `39` status `ready` deltaP `5.8748` edge `73.1993` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `655.9131` n `39` status `ready` deltaP `-4.2201` edge `54.6973` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `226.0179` n `38` status `ready` deltaP `-2.2224` edge `18.8991` maxDD `-1.9569`
- `market_context_high->unknown_1h` score `191.4465` n `38` status `ready` deltaP `5.468` edge `15.9366` maxDD `-0.5344`
- `market_context_high->crypto_alt_24h` score `12.4207` n `33` status `ready` deltaP `22.5537` edge `0.9507` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `9.1195` n `33` status `ready` deltaP `20.644` edge `0.7006` maxDD `-4.5951`
- `market_context_high->equity_24h` score `4.4837` n `33` status `ready` deltaP `19.7443` edge `0.3272` maxDD `-5.1486`
- `market_context_high->commodity_24h` score `3.301` n `33` status `ready` deltaP `34.6749` edge `0.2271` maxDD `-2.1381`
- `market_context_high->metal_24h` score `3.207` n `33` status `ready` deltaP `23.6585` edge `0.1513` maxDD `-1.6753`
- `market_context_high->index_24h` score `2.6886` n `33` status `ready` deltaP `28.6932` edge `0.0573` maxDD `-0.2963`
- `market_context_high->crypto_alt_1h` score `2.266` n `38` status `ready` deltaP `25.6303` edge `0.041` maxDD `-0.8425`
- `news_risk_high->commodity_24h` score `2.074` n `39` status `ready` deltaP `26.7495` edge `0.1138` maxDD `-0.4321`
- `market_context_high->commodity_1h` score `1.2918` n `38` status `ready` deltaP `15.5531` edge `0.0264` maxDD `-0.4615`
- `news_risk_high->fx_4h` score `1.0475` n `39` status `ready` deltaP `17.4015` edge `0.0059` maxDD `-0.1029`
- `market_context_high->commodity_4h` score `0.8569` n `38` status `ready` deltaP `11.0959` edge `0.0762` maxDD `-0.8915`
- `news_risk_high->metal_4h` score `0.8147` n `39` status `ready` deltaP `15.5449` edge `-0.0016` maxDD `-0.0649`
- `news_risk_high->commodity_4h` score `0.4082` n `39` status `ready` deltaP `9.6115` edge `0.0214` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.1525` n `39` status `ready` deltaP `6.8786` edge `-0.0006` maxDD `-0.056`
- `market_context_high->fx_4h` score `-0.0792` n `38` status `ready` deltaP `6.0654` edge `-0.0037` maxDD `-0.4183`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

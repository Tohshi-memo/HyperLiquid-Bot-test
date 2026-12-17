# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T17:37:52.266257+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9039`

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

- `market_context_high->unknown_24h` score `961.8774` n `33` status `ready` deltaP `3.4722` edge `80.1333` maxDD `0.0`
- `news_risk_high->unknown_4h` score `874.9176` n `39` status `ready` deltaP `5.4175` edge `72.8809` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `659.3955` n `39` status `ready` deltaP `-4.2201` edge `54.9875` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `222.1605` n `38` status `ready` deltaP `-2.6797` edge `18.5807` maxDD `-1.9569`
- `market_context_high->unknown_1h` score `186.0465` n `38` status `ready` deltaP `5.6177` edge `15.4856` maxDD `-0.5344`
- `market_context_high->crypto_alt_24h` score `14.0512` n `33` status `ready` deltaP `24.2898` edge `1.075` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `11.1003` n `33` status `ready` deltaP `22.3801` edge `0.8541` maxDD `-4.5951`
- `market_context_high->equity_24h` score `5.7963` n `33` status `ready` deltaP `20.6124` edge `0.4308` maxDD `-5.1486`
- `market_context_high->commodity_24h` score `3.6112` n `33` status `ready` deltaP `36.411` edge `0.2553` maxDD `-2.1381`
- `market_context_high->metal_24h` score `3.5226` n `33` status `ready` deltaP `24.8738` edge `0.1695` maxDD `-1.6753`
- `market_context_high->index_24h` score `2.8117` n `33` status `ready` deltaP `28.8668` edge `0.0664` maxDD `-0.2963`
- `news_risk_high->commodity_24h` score `2.3842` n `39` status `ready` deltaP `28.4856` edge `0.142` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.332` n `38` status `ready` deltaP `25.9297` edge `0.0445` maxDD `-0.8425`
- `market_context_high->commodity_1h` score `1.2906` n `38` status `ready` deltaP `15.5531` edge `0.0263` maxDD `-0.4615`
- `news_risk_high->fx_4h` score `1.174` n `39` status `ready` deltaP `18.7735` edge `0.0073` maxDD `-0.1029`
- `news_risk_high->metal_4h` score `1.035` n `39` status `ready` deltaP `17.0693` edge `0.0066` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `0.9397` n `38` status `ready` deltaP `12.163` edge `0.0797` maxDD `-0.8915`
- `news_risk_high->commodity_4h` score `0.491` n `39` status `ready` deltaP `10.6786` edge `0.0249` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.2242` n `39` status `ready` deltaP `7.9265` edge `0.0016` maxDD `-0.056`
- `market_context_high->fx_4h` score `0.003` n `38` status `ready` deltaP `7.4374` edge `-0.0023` maxDD `-0.4183`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

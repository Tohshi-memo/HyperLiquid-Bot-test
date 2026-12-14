# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T13:52:45.967010+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9226`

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

- `market_context_high->unknown_24h` score `888.3853` n `48` status `ready` deltaP `3.6458` edge `74.0078` maxDD `0.0`
- `news_risk_high->unknown_4h` score `718.1534` n `39` status `ready` deltaP `0.8443` edge `59.8477` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `353.6197` n `48` status `ready` deltaP `8.5366` edge `29.4114` maxDD `0.0`
- `market_context_high->unknown_1h` score `135.1873` n `48` status `ready` deltaP `2.7695` edge `11.2542` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `14.5263` n `48` status `ready` deltaP `30.0347` edge `1.0763` maxDD `-2.2802`
- `market_context_high->equity_24h` score `8.6101` n `48` status `ready` deltaP `27.0833` edge `1.0091` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `6.7473` n `48` status `ready` deltaP `19.0972` edge `0.816` maxDD `-4.5951`
- `market_context_high->fx_4h` score `2.3416` n `48` status `ready` deltaP `28.7601` edge `0.0247` maxDD `-0.0372`
- `market_context_high->index_24h` score `2.0959` n `48` status `ready` deltaP `29.1667` edge `0.0988` maxDD `-0.2963`
- `market_context_high->metal_24h` score `2.0324` n `48` status `ready` deltaP `23.0902` edge `0.1609` maxDD `-1.6753`
- `market_context_high->metal_4h` score `2.0197` n `48` status `ready` deltaP `18.4451` edge `0.0676` maxDD `-0.1143`
- `news_risk_high->metal_4h` score `1.6611` n `39` status `ready` deltaP `21.49` edge `0.0293` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `1.1954` n `48` status `ready` deltaP `13.1113` edge `0.0548` maxDD `-2.0741`
- `market_context_high->fx_24h` score `1.1446` n `48` status `ready` deltaP `16.8403` edge `0.0203` maxDD `-0.3081`
- `news_risk_high->commodity_4h` score `0.9221` n `39` status `ready` deltaP `16.014` edge `0.0446` maxDD `-0.3182`
- `news_risk_high->fx_4h` score `0.798` n `39` status `ready` deltaP `14.6576` edge `0.0034` maxDD `-0.1029`
- `market_context_high->crypto_alt_4h` score `0.7308` n `48` status `ready` deltaP `6.3516` edge `0.105` maxDD `-3.5821`
- `market_context_high->fx_1h` score `0.6447` n `48` status `ready` deltaP `15.0324` edge `0.0042` maxDD `-0.0747`
- `market_context_high->crypto_major_4h` score `0.4384` n `48` status `ready` deltaP `0.813` edge `0.3163` maxDD `-13.5743`
- `market_context_high->crypto_major_1h` score `0.3458` n `48` status `ready` deltaP `3.4057` edge `0.0895` maxDD `-2.4297`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

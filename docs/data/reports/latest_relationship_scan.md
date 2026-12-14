# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T13:37:42.934794+00:00`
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

- `market_context_high->unknown_24h` score `888.1009` n `48` status `ready` deltaP `3.6458` edge `73.9841` maxDD `0.0`
- `news_risk_high->unknown_4h` score `711.1442` n `39` status `ready` deltaP `0.8443` edge `59.2636` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `346.6105` n `48` status `ready` deltaP `8.5366` edge `28.8273` maxDD `0.0`
- `market_context_high->unknown_1h` score `128.3629` n `48` status `ready` deltaP `2.7695` edge `10.6855` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `14.4621` n `48` status `ready` deltaP `29.8611` edge `1.0721` maxDD `-2.2802`
- `market_context_high->equity_24h` score `8.5324` n `48` status `ready` deltaP `26.9097` edge `1.0003` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `6.7434` n `48` status `ready` deltaP `19.0972` edge `0.8155` maxDD `-4.5951`
- `market_context_high->fx_4h` score `2.3282` n `48` status `ready` deltaP `28.6077` edge `0.0246` maxDD `-0.0372`
- `market_context_high->index_24h` score `2.0846` n `48` status `ready` deltaP `28.9931` edge `0.0985` maxDD `-0.2963`
- `market_context_high->metal_4h` score `2.0403` n `48` status `ready` deltaP `18.5976` edge `0.0683` maxDD `-0.1143`
- `market_context_high->metal_24h` score `2.0308` n `48` status `ready` deltaP `23.0902` edge `0.1607` maxDD `-1.6753`
- `news_risk_high->metal_4h` score `1.6817` n `39` status `ready` deltaP `21.6425` edge `0.03` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `1.199` n `48` status `ready` deltaP `13.1113` edge `0.0551` maxDD `-2.0741`
- `market_context_high->fx_24h` score `1.1283` n `48` status `ready` deltaP `16.6667` edge `0.0201` maxDD `-0.3081`
- `news_risk_high->commodity_4h` score `0.9221` n `39` status `ready` deltaP `16.014` edge `0.0446` maxDD `-0.3182`
- `news_risk_high->fx_4h` score `0.7846` n `39` status `ready` deltaP `14.5052` edge `0.0033` maxDD `-0.1029`
- `market_context_high->crypto_alt_4h` score `0.7454` n `48` status `ready` deltaP `6.504` edge `0.1052` maxDD `-3.5821`
- `market_context_high->fx_1h` score `0.6447` n `48` status `ready` deltaP `15.0324` edge `0.0042` maxDD `-0.0747`
- `market_context_high->crypto_major_4h` score `0.4565` n `48` status `ready` deltaP `0.9655` edge `0.3176` maxDD `-13.5743`
- `market_context_high->crypto_major_1h` score `0.359` n `48` status `ready` deltaP `3.5554` edge `0.0902` maxDD `-2.4297`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

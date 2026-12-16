# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T05:52:28.248184+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8553`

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

- `market_context_high->unknown_24h` score `852.0745` n `41` status `ready` deltaP `4.8611` edge `70.9738` maxDD `0.0`
- `news_risk_high->unknown_4h` score `753.0209` n `39` status `ready` deltaP `2.0638` edge `62.7452` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `467.0525` n `41` status `ready` deltaP `9.7561` edge `38.856` maxDD `0.0`
- `market_context_high->unknown_1h` score `239.7064` n `41` status `ready` deltaP `3.6732` edge `19.9581` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `20.9946` n `41` status `ready` deltaP `38.8127` edge `1.5568` maxDD `-2.2802`
- `news_risk_high->unknown_24h` score `17.2299` n `39` status `ready` deltaP `-2.8312` edge `1.4644` maxDD `-0.1095`
- `market_context_high->crypto_major_24h` score `12.5931` n `41` status `ready` deltaP `33.761` edge `1.4677` maxDD `-4.5951`
- `market_context_high->equity_24h` score `12.4389` n `41` status `ready` deltaP `41.1035` edge `1.4065` maxDD `-5.197`
- `news_risk_high->commodity_24h` score `4.9597` n `39` status `ready` deltaP `43.5898` edge `0.3715` maxDD `-0.4321`
- `market_context_high->index_24h` score `3.2432` n `41` status `ready` deltaP `43.6992` edge `0.149` maxDD `-0.2963`
- `market_context_high->crypto_alt_1h` score `2.2277` n `41` status `ready` deltaP `20.195` edge `0.0936` maxDD `-2.0741`
- `market_context_high->fx_4h` score `2.1919` n `41` status `ready` deltaP `27.7439` edge `0.019` maxDD `-0.0372`
- `market_context_high->metal_4h` score `2.16` n `41` status `ready` deltaP `19.5122` edge `0.0721` maxDD `-0.108`
- `market_context_high->metal_24h` score `2.0967` n `41` status `ready` deltaP `17.937` edge `0.2035` maxDD `-1.6753`
- `news_risk_high->metal_4h` score `1.6047` n `39` status `ready` deltaP `20.5754` edge `0.0307` maxDD `-0.0649`
- `news_risk_high->fx_4h` score `0.9395` n `39` status `ready` deltaP `16.4869` edge `0.003` maxDD `-0.1029`
- `news_risk_high->commodity_4h` score `0.8787` n `39` status `ready` deltaP `15.4042` edge `0.0431` maxDD `-0.3182`
- `market_context_high->fx_24h` score `0.8214` n `41` status `ready` deltaP `18.6145` edge `0.0184` maxDD `-0.3081`
- `market_context_high->commodity_24h` score `0.6968` n `41` status `ready` deltaP `17.8862` edge `0.1419` maxDD `-8.0776`
- `market_context_high->fx_1h` score `0.5761` n `41` status `ready` deltaP `13.8637` edge `0.0032` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T04:52:30.892784+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `4361`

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

- `market_context_high->unknown_4h` score `967.4495` n `51` status `ready` deltaP `3.6585` edge `80.5964` maxDD `0.0`
- `market_context_high->unknown_1h` score `230.9162` n `51` status `ready` deltaP `3.7131` edge `19.2269` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `68.4544` n `51` status `ready` deltaP `69.9653` edge `5.2381` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `58.6973` n `51` status `ready` deltaP `65.4514` edge `4.4551` maxDD `0.0`
- `market_context_high->equity_24h` score `28.5166` n `51` status `ready` deltaP `38.3681` edge `2.1206` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `23.9075` n `51` status `ready` deltaP `49.3424` edge `1.722` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `18.7134` n `51` status `ready` deltaP `43.0715` edge `1.3301` maxDD `-3.2901`
- `news_risk_high->crypto_alt_4h` score `9.1736` n `48` status `ready` deltaP `32.1646` edge `0.7356` maxDD `-11.8448`
- `market_context_high->equity_4h` score `8.0177` n `51` status `ready` deltaP `35.7754` edge `0.4575` maxDD `-1.229`
- `market_context_high->index_24h` score `6.4479` n `51` status `ready` deltaP `42.7083` edge `0.2526` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `6.2582` n `48` status `ready` deltaP `23.7296` edge `0.8749` maxDD `-15.4607`
- `market_context_high->commodity_24h` score `6.032` n `51` status `ready` deltaP `39.4914` edge `0.6024` maxDD `-3.3879`
- `news_risk_high->crypto_major_1h` score `2.9145` n `60` status `ready` deltaP `11.7565` edge `0.2929` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.8464` n `48` status `ready` deltaP `34.3496` edge `0.0265` maxDD `-0.1304`
- `market_context_high->index_4h` score `2.1467` n `51` status `ready` deltaP `21.745` edge `0.0616` maxDD `-0.214`
- `market_context_high->crypto_major_1h` score `1.8101` n `51` status `ready` deltaP `9.9918` edge `0.2858` maxDD `-6.9613`
- `market_context_high->crypto_alt_1h` score `1.42` n `51` status `ready` deltaP `7.1328` edge `0.231` maxDD `-5.387`
- `news_risk_high->commodity_4h` score `1.2544` n `48` status `ready` deltaP `26.9309` edge `0.0251` maxDD `-0.506`
- `news_risk_high->crypto_alt_1h` score `0.4605` n `60` status `ready` deltaP `0.8583` edge `0.1663` maxDD `-6.039`
- `news_risk_high->commodity_1h` score `0.4119` n `60` status `ready` deltaP `10.7285` edge `0.0082` maxDD `-0.1532`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

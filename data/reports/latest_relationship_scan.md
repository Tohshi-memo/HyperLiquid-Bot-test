# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T04:22:28.915600+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `4313`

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

- `market_context_high->unknown_4h` score `967.6451` n `51` status `ready` deltaP `3.6585` edge `80.6127` maxDD `0.0`
- `market_context_high->unknown_1h` score `231.2162` n `51` status `ready` deltaP `3.7131` edge `19.2519` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `68.386` n `51` status `ready` deltaP `69.9653` edge `5.2324` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `58.6227` n `51` status `ready` deltaP `65.1042` edge `4.4512` maxDD `0.0`
- `market_context_high->equity_24h` score `28.4362` n `51` status `ready` deltaP `38.3681` edge `2.1139` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `24.0363` n `51` status `ready` deltaP `49.6473` edge `1.7307` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `18.775` n `51` status `ready` deltaP `43.3764` edge `1.3332` maxDD `-3.2901`
- `market_context_high->equity_4h` score `8.0601` n `51` status `ready` deltaP `36.0802` edge `0.459` maxDD `-1.229`
- `market_context_high->index_24h` score `6.4069` n `51` status `ready` deltaP `42.3611` edge `0.2515` maxDD `0.0`
- `market_context_high->commodity_24h` score `6.0312` n `51` status `ready` deltaP `39.4914` edge `0.6023` maxDD `-3.3879`
- `news_risk_high->crypto_alt_4h` score `5.2241` n `48` status `ready` deltaP `28.3028` edge `0.6956` maxDD `-13.4955`
- `news_risk_high->crypto_major_4h` score `5.0213` n `48` status `ready` deltaP `19.8679` edge `0.7651` maxDD `-16.6369`
- `news_risk_high->crypto_major_1h` score `3.2374` n `60` status `ready` deltaP `13.2734` edge `0.3097` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.838` n `48` status `ready` deltaP `34.3496` edge `0.0258` maxDD `-0.1304`
- `market_context_high->index_4h` score `2.1735` n `51` status `ready` deltaP `22.0499` edge `0.0618` maxDD `-0.214`
- `market_context_high->crypto_major_1h` score `1.789` n `51` status `ready` deltaP `9.8421` edge `0.2841` maxDD `-6.9613`
- `market_context_high->crypto_alt_1h` score `1.4005` n `51` status `ready` deltaP `6.9831` edge `0.2295` maxDD `-5.387`
- `news_risk_high->commodity_4h` score `0.9386` n `48` status `ready` deltaP `23.0691` edge `0.0203` maxDD `-0.6337`
- `news_risk_high->crypto_alt_1h` score `0.6626` n `60` status `ready` deltaP `2.3752` edge `0.1821` maxDD `-6.039`
- `news_risk_high->commodity_1h` score `0.4096` n `60` status `ready` deltaP `10.7285` edge `0.0079` maxDD `-0.1532`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

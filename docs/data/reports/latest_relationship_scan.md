# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T10:22:22.969488+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `4052`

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

- `market_context_high->unknown_4h` score `493.3296` n `73` status `ready` deltaP `2.4411` edge `41.1012` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `44.443` n `73` status `ready` deltaP `47.2579` edge `3.5671` maxDD `-10.6187`
- `market_context_high->crypto_alt_24h` score `30.0439` n `73` status `ready` deltaP `41.084` edge `2.6638` maxDD `-29.7225`
- `market_context_high->crypto_major_4h` score `18.8141` n `73` status `ready` deltaP `44.3848` edge `1.3306` maxDD `-3.3591`
- `market_context_high->equity_24h` score `18.6509` n `73` status `ready` deltaP `28.4912` edge `1.369` maxDD `-0.0427`
- `market_context_high->commodity_24h` score `7.6041` n `73` status `ready` deltaP `41.3741` edge `0.4502` maxDD `-3.3879`
- `market_context_high->crypto_alt_4h` score `6.3752` n `73` status `ready` deltaP `25.9606` edge `0.9008` maxDD `-14.856`
- `market_context_high->index_24h` score `4.4867` n `73` status `ready` deltaP `30.2083` edge `0.1725` maxDD `0.0`
- `market_context_high->equity_4h` score `3.9068` n `73` status `ready` deltaP `18.4806` edge `0.2725` maxDD `-1.6108`
- `market_context_high->crypto_major_1h` score `1.4911` n `73` status `ready` deltaP `11.2542` edge `0.2405` maxDD `-7.2824`
- `market_context_high->fx_1h` score `0.7028` n `73` status `ready` deltaP `12.7963` edge `0.0016` maxDD `-0.2674`
- `market_context_high->index_4h` score `0.5387` n `73` status `ready` deltaP `7.5196` edge `0.0391` maxDD `-0.214`
- `market_context_high->crypto_alt_1h` score `0.5061` n `73` status `ready` deltaP `1.9645` edge `0.1737` maxDD `-7.0867`
- `market_context_high->commodity_4h` score `0.2466` n `73` status `ready` deltaP `4.1994` edge `0.0688` maxDD `-1.0997`
- `market_context_high->fx_4h` score `0.0704` n `73` status `ready` deltaP `12.4122` edge `-0.0032` maxDD `-1.3089`
- `market_context_high->commodity_1h` score `-0.0679` n `73` status `ready` deltaP `6.7406` edge `0.0025` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.2169` n `73` status `ready` deltaP `2.1225` edge `0.0031` maxDD `-0.2714`
- `market_context_high->equity_1h` score `-0.6472` n `73` status `ready` deltaP `-1.0438` edge `0.0079` maxDD `-3.0464`
- `market_context_high->fx_24h` score `-0.7251` n `73` status `ready` deltaP `13.3014` edge `0.0306` maxDD `-5.0429`
- `market_context_high->metal_1h` score `-1.9414` n `73` status `ready` deltaP `-12.0704` edge `-0.0188` maxDD `-1.0013`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

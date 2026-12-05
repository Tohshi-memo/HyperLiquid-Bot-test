# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T10:37:28.207485+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `4002`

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

- `market_context_high->unknown_4h` score `513.1725` n `72` status `ready` deltaP `2.4221` edge `42.7549` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `45.5675` n `72` status `ready` deltaP `48.4375` edge `3.6284` maxDD `-8.9886`
- `market_context_high->crypto_alt_24h` score `31.5321` n `72` status `ready` deltaP `42.1875` edge `2.7373` maxDD `-26.603`
- `market_context_high->equity_24h` score `19.2117` n `72` status `ready` deltaP `29.8611` edge `1.4019` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `18.9544` n `72` status `ready` deltaP `44.3089` edge `1.3428` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `10.1516` n `72` status `ready` deltaP `26.9309` edge `0.9139` maxDD `-14.4644`
- `market_context_high->commodity_24h` score `7.6682` n `72` status `ready` deltaP `41.3194` edge `0.4559` maxDD `-3.3879`
- `market_context_high->index_24h` score `4.5402` n `72` status `ready` deltaP `30.3819` edge `0.1758` maxDD `0.0`
- `market_context_high->equity_4h` score `4.163` n `72` status `ready` deltaP `19.5461` edge `0.2803` maxDD `-1.4288`
- `market_context_high->crypto_major_1h` score `1.4602` n `72` status `ready` deltaP `10.6454` edge `0.2406` maxDD `-7.2824`
- `market_context_high->fx_1h` score `0.6679` n `72` status `ready` deltaP `12.3752` edge `0.0015` maxDD `-0.2674`
- `market_context_high->index_4h` score `0.6241` n `72` status `ready` deltaP `8.4519` edge `0.04` maxDD `-0.214`
- `market_context_high->crypto_alt_1h` score `0.5444` n `72` status `ready` deltaP `2.4617` edge `0.1753` maxDD `-7.0867`
- `market_context_high->commodity_4h` score `0.1941` n `72` status `ready` deltaP `3.4383` edge `0.0695` maxDD `-1.0997`
- `market_context_high->fx_4h` score `0.1111` n `72` status `ready` deltaP `13.2113` edge `-0.0033` maxDD `-1.3089`
- `market_context_high->commodity_1h` score `-0.0338` n `72` status `ready` deltaP `7.352` edge `0.0028` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.1748` n `72` status `ready` deltaP `2.9025` edge `0.0033` maxDD `-0.2714`
- `market_context_high->equity_1h` score `-0.5998` n `72` status `ready` deltaP `-0.2827` edge `0.0089` maxDD `-3.0464`
- `market_context_high->fx_24h` score `-0.7813` n `72` status `ready` deltaP `12.6736` edge `0.0301` maxDD `-5.0429`
- `market_context_high->metal_1h` score `-2.012` n `72` status `ready` deltaP `-12.9075` edge `-0.0191` maxDD `-1.0013`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

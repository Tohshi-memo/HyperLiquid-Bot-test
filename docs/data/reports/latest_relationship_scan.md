# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T06:07:25.874399+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `6628`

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

- `market_context_high->unknown_4h` score `551.2477` n `90` status `ready` deltaP `2.5474` edge `45.927` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `30.0924` n `90` status `ready` deltaP `31.2153` edge `2.7828` maxDD `-29.3231`
- `market_context_high->equity_24h` score `13.5659` n `90` status `ready` deltaP `22.9862` edge `0.9969` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `8.4433` n `90` status `ready` deltaP `30.4302` edge `1.09` maxDD `-11.165`
- `market_context_high->crypto_alt_24h` score `6.6815` n `90` status `ready` deltaP `26.0763` edge `1.7294` maxDD `-73.064`
- `market_context_high->commodity_24h` score `6.6228` n `90` status `ready` deltaP `41.5278` edge `0.3674` maxDD `-3.3879`
- `market_context_high->index_24h` score `3.7874` n `90` status `ready` deltaP `27.2569` edge `0.1339` maxDD `0.0`
- `market_context_high->crypto_alt_4h` score `2.9774` n `90` status `ready` deltaP `14.4411` edge `0.7251` maxDD `-23.839`
- `market_context_high->fx_1h` score `0.5504` n `90` status `ready` deltaP `10.9215` edge `0.0014` maxDD `-0.2674`
- `market_context_high->crypto_major_1h` score `0.4712` n `90` status `ready` deltaP `4.7272` edge `0.1808` maxDD `-9.4855`
- `market_context_high->equity_4h` score `0.4428` n `90` status `ready` deltaP `6.7784` edge `0.1814` maxDD `-4.2518`
- `market_context_high->commodity_4h` score `-0.1062` n `90` status `ready` deltaP `1.9343` edge `0.0545` maxDD `-1.0997`
- `market_context_high->commodity_1h` score `-0.1791` n `90` status `ready` deltaP `4.7671` edge `0.0014` maxDD `-1.1581`
- `market_context_high->crypto_alt_1h` score `-0.206` n `90` status `ready` deltaP `-0.6787` edge `0.1357` maxDD `-8.9397`
- `market_context_high->fx_4h` score `-0.2512` n `90` status `ready` deltaP `7.754` edge `-0.0021` maxDD `-1.3089`
- `market_context_high->index_1h` score `-0.3472` n `90` status `ready` deltaP `-0.1098` edge `0.0015` maxDD `-0.2889`
- `market_context_high->fx_24h` score `-0.5203` n `90` status `ready` deltaP `14.8264` edge `0.0375` maxDD `-5.0429`
- `market_context_high->index_4h` score `-0.6261` n `90` status `ready` deltaP `-3.6349` edge `0.0276` maxDD `-0.3575`
- `market_context_high->equity_1h` score `-0.7865` n `90` status `ready` deltaP `-2.2056` edge `-0.0011` maxDD `-3.1358`
- `market_context_high->metal_1h` score `-1.6216` n `90` status `ready` deltaP `-8.6128` edge `-0.0152` maxDD `-1.0013`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

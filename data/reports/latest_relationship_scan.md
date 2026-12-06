# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T21:22:32.449307+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `64`

- Symbol pattern count: `5827`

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

- `market_context_high->unknown_4h` score `780.1121` n `36` status `ready` deltaP `4.1159` edge `64.9819` maxDD `0.0`
- `market_context_high->unknown_1h` score `231.5438` n `36` status `ready` deltaP `2.5282` edge `19.2871` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `61.2854` n `36` status `ready` deltaP `67.1875` edge `4.6592` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `54.6044` n `36` status `ready` deltaP `62.5` edge `4.1337` maxDD `0.0`
- `market_context_high->equity_24h` score `30.5228` n `36` status `ready` deltaP `41.3194` edge `2.2681` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `25.4265` n `36` status `ready` deltaP `53.1673` edge `1.7695` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `20.2096` n `36` status `ready` deltaP `49.0854` edge `1.3569` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `14.6462` n `53` status `ready` deltaP `33.3036` edge `1.0617` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `10.9695` n `53` status `ready` deltaP `30.2175` edge `0.7923` maxDD `-3.0365`
- `market_context_high->commodity_24h` score `10.0172` n `36` status `ready` deltaP `26.0417` edge `0.7535` maxDD `-3.3879`
- `market_context_high->equity_4h` score `7.9108` n `36` status `ready` deltaP `37.4322` edge `0.4185` maxDD `-0.0388`
- `market_context_high->index_24h` score `6.8477` n `36` status `ready` deltaP `47.9167` edge `0.2512` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `6.1354` n `36` status `ready` deltaP `18.3799` edge `0.4568` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.3372` n `36` status `ready` deltaP `16.1344` edge `0.385` maxDD `-1.8238`
- `news_risk_high->fx_4h` score `3.247` n `53` status `ready` deltaP `39.3264` edge `0.0267` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `3.1691` n `53` status `ready` deltaP `38.1069` edge `0.0343` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.5687` n `53` status `ready` deltaP `11.0948` edge `0.2685` maxDD `-8.2723`
- `market_context_high->commodity_4h` score `2.3633` n `36` status `ready` deltaP `19.8679` edge `0.1074` maxDD `-1.0997`
- `market_context_high->index_4h` score `1.8349` n `36` status `ready` deltaP `18.5976` edge `0.0566` maxDD `-0.214`
- `news_risk_high->crypto_alt_1h` score `1.301` n `53` status `ready` deltaP `5.0757` edge `0.1709` maxDD `-6.039`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

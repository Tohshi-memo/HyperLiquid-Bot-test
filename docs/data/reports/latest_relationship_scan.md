# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T19:52:31.298603+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `64`

- Symbol pattern count: `5891`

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

- `market_context_high->unknown_4h` score `729.1827` n `36` status `ready` deltaP `3.9634` edge `60.7388` maxDD `0.0`
- `market_context_high->unknown_1h` score `230.417` n `36` status `ready` deltaP `2.5282` edge `19.1932` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `62.4367` n `36` status `ready` deltaP `68.2292` edge `4.7482` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `55.4424` n `36` status `ready` deltaP `63.1944` edge `4.1989` maxDD `0.0`
- `market_context_high->equity_24h` score `30.5396` n `36` status `ready` deltaP `41.3194` edge `2.2695` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `25.4519` n `36` status `ready` deltaP `53.3198` edge `1.7706` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `20.2132` n `36` status `ready` deltaP `49.0854` edge `1.3572` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `14.6716` n `53` status `ready` deltaP `33.4561` edge `1.0628` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `10.9731` n `53` status `ready` deltaP `30.2175` edge `0.7926` maxDD `-3.0365`
- `market_context_high->commodity_24h` score `10.1653` n `36` status `ready` deltaP `27.0834` edge `0.7589` maxDD `-3.3879`
- `market_context_high->equity_4h` score `7.9217` n `36` status `ready` deltaP `37.5846` edge `0.4184` maxDD `-0.0388`
- `market_context_high->index_24h` score `6.8333` n `36` status `ready` deltaP `47.9167` edge `0.25` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `6.3249` n `36` status `ready` deltaP `18.9787` edge `0.4686` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.5231` n `36` status `ready` deltaP `16.8829` edge `0.3955` maxDD `-1.8238`
- `news_risk_high->fx_4h` score `3.2592` n `53` status `ready` deltaP `39.4789` edge `0.0267` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `3.1847` n `53` status `ready` deltaP `38.1069` edge `0.0356` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.7582` n `53` status `ready` deltaP `11.6936` edge `0.2803` maxDD `-8.2723`
- `market_context_high->commodity_4h` score `2.3789` n `36` status `ready` deltaP `19.8679` edge `0.1087` maxDD `-1.0997`
- `market_context_high->index_4h` score `1.7935` n `36` status `ready` deltaP `18.1402` edge `0.0562` maxDD `-0.214`
- `news_risk_high->crypto_alt_1h` score `1.4869` n `53` status `ready` deltaP `5.8242` edge `0.1814` maxDD `-6.039`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T20:22:26.888517+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `64`

- Symbol pattern count: `5875`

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

- `market_context_high->unknown_4h` score `743.1711` n `36` status `ready` deltaP `3.9634` edge `61.9045` maxDD `0.0`
- `market_context_high->unknown_1h` score `233.0282` n `36` status `ready` deltaP `2.5282` edge `19.4108` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `62.0226` n `36` status `ready` deltaP `67.8819` edge `4.716` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `55.129` n `36` status `ready` deltaP `62.8472` edge `4.1751` maxDD `0.0`
- `market_context_high->equity_24h` score `30.5132` n `36` status `ready` deltaP `41.3194` edge `2.2673` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `25.4253` n `36` status `ready` deltaP `53.1673` edge `1.7694` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `20.2132` n `36` status `ready` deltaP `49.0854` edge `1.3572` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `14.645` n `53` status `ready` deltaP `33.3036` edge `1.0616` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `10.9731` n `53` status `ready` deltaP `30.2175` edge `0.7926` maxDD `-3.0365`
- `market_context_high->commodity_24h` score `10.1159` n `36` status `ready` deltaP `26.7361` edge `0.7571` maxDD `-3.3879`
- `market_context_high->equity_4h` score `7.8734` n `36` status `ready` deltaP `37.2798` edge `0.4164` maxDD `-0.0388`
- `market_context_high->index_24h` score `6.8357` n `36` status `ready` deltaP `47.9167` edge `0.2502` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `6.2493` n `36` status `ready` deltaP `18.6793` edge `0.4643` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.4595` n `36` status `ready` deltaP `16.5835` edge `0.3922` maxDD `-1.8238`
- `news_risk_high->fx_4h` score `3.2592` n `53` status `ready` deltaP `39.4789` edge `0.0267` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `3.1811` n `53` status `ready` deltaP `38.1069` edge `0.0353` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.6827` n `53` status `ready` deltaP `11.3942` edge `0.276` maxDD `-8.2723`
- `market_context_high->commodity_4h` score `2.3753` n `36` status `ready` deltaP `19.8679` edge `0.1084` maxDD `-1.0997`
- `market_context_high->index_4h` score `1.7801` n `36` status `ready` deltaP `17.9878` edge `0.0561` maxDD `-0.214`
- `news_risk_high->crypto_alt_1h` score `1.4233` n `53` status `ready` deltaP `5.5248` edge `0.1781` maxDD `-6.039`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

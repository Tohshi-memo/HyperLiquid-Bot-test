# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-11T21:07:28.780553+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9725`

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

- `market_context_high->unknown_24h` score `481.8635` n `31` status `ready` deltaP `2.0833` edge `40.1414` maxDD `0.0`
- `market_context_high->unknown_4h` score `344.2903` n `33` status `ready` deltaP `1.3904` edge `28.6921` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `63.0122` n `49` status `ready` deltaP `44.9193` edge `5.0632` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `48.3024` n `49` status `ready` deltaP `37.5` edge `3.7752` maxDD `0.0`
- `market_context_high->equity_24h` score `29.775` n `31` status `ready` deltaP `44.6181` edge `2.1838` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `17.5811` n `33` status `ready` deltaP `45.0065` edge `1.1928` maxDD `-1.5535`
- `news_risk_high->equity_24h` score `16.5364` n `49` status `ready` deltaP `38.4957` edge `1.1386` maxDD `-0.7099`
- `news_risk_high->unknown_1h` score `12.0587` n `49` status `ready` deltaP `0.5193` edge `1.0168` maxDD `-0.5632`
- `news_risk_high->crypto_major_4h` score `11.7432` n `49` status `ready` deltaP `30.6589` edge `0.8277` maxDD `-3.2794`
- `market_context_high->crypto_alt_24h` score `9.6008` n `31` status `ready` deltaP `34.2742` edge `0.5786` maxDD `-0.2287`
- `news_risk_high->metal_24h` score `9.187` n `49` status `ready` deltaP `63.0634` edge `0.3494` maxDD `-0.0059`
- `news_risk_high->crypto_alt_4h` score `7.7171` n `49` status `ready` deltaP `27.1528` edge `0.5417` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `6.0226` n `49` status `ready` deltaP `33.8861` edge `0.3249` maxDD `-0.5806`
- `market_context_high->crypto_alt_4h` score `5.8816` n `33` status `ready` deltaP `23.3186` edge `0.3854` maxDD `-2.0577`
- `news_risk_high->index_24h` score `5.2477` n `49` status `ready` deltaP `42.1839` edge `0.1703` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `4.24` n `49` status `ready` deltaP `45.0131` edge `0.0722` maxDD `-0.183`
- `market_context_high->crypto_major_1h` score `3.68` n `33` status `ready` deltaP `11.8037` edge `0.2582` maxDD `-1.0848`
- `market_context_high->index_24h` score `3.2637` n `31` status `ready` deltaP `24.5407` edge `0.1471` maxDD `-0.432`
- `market_context_high->metal_24h` score `2.7111` n `31` status `ready` deltaP `13.4913` edge `0.183` maxDD `-1.0949`
- `news_risk_high->fx_4h` score `2.6314` n `49` status `ready` deltaP `32.818` edge `0.0186` maxDD `-0.1146`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

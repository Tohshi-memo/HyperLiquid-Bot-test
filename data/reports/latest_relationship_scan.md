# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T09:37:36.603161+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10101`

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

- `market_context_high->unknown_24h` score `804.1835` n `31` status `ready` deltaP `3.2986` edge `66.9933` maxDD `0.0`
- `news_risk_high->unknown_24h` score `126.8939` n `49` status `ready` deltaP `3.2986` edge `10.5525` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `80.1251` n `49` status `ready` deltaP `44.2248` edge `6.4939` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `69.0131` n `49` status `ready` deltaP `39.5833` edge `5.4872` maxDD `0.0`
- `market_context_high->equity_24h` score `30.3802` n `31` status `ready` deltaP `47.7431` edge `2.2134` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `30.3115` n `31` status `ready` deltaP `36.3575` edge `2.2906` maxDD `-0.2287`
- `market_context_high->crypto_major_4h` score `20.9226` n `31` status `ready` deltaP `51.0671` edge `1.4031` maxDD `0.0`
- `market_context_high->crypto_major_24h` score `18.141` n `31` status `ready` deltaP `14.8633` edge `1.6593` maxDD `-16.7312`
- `news_risk_high->equity_24h` score `17.1416` n `49` status `ready` deltaP `41.6207` edge `1.1682` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `12.7572` n `49` status `ready` deltaP `30.6589` edge `0.9122` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `9.3297` n `49` status `ready` deltaP `27.0003` edge `0.6771` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `8.7624` n `31` status `ready` deltaP `28.0537` edge `0.5939` maxDD `-2.0577`
- `news_risk_high->unknown_1h` score `8.2653` n `49` status `ready` deltaP `1.5672` edge `0.6937` maxDD `-0.5632`
- `news_risk_high->commodity_24h` score `7.2438` n `49` status `ready` deltaP `41.3513` edge `0.3769` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.577` n `49` status `ready` deltaP `47.7395` edge `0.1607` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.3877` n `49` status `ready` deltaP `48.8273` edge `0.1277` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `4.7793` n `31` status `ready` deltaP `16.7616` edge `0.3152` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.2874` n `49` status `ready` deltaP `45.4704` edge `0.0731` maxDD `-0.183`
- `market_context_high->index_24h` score `3.5929` n `31` status `ready` deltaP `30.0963` edge `0.1375` maxDD `-0.432`
- `news_risk_high->fx_4h` score `2.3761` n `49` status `ready` deltaP `30.2265` edge `0.0146` maxDD `-0.1146`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

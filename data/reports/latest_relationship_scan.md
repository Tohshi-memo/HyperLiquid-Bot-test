# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T08:52:28.223733+00:00`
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

- `news_risk_high->unknown_24h` score `102.2027` n `49` status `ready` deltaP `3.2986` edge `8.4949` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `80.358` n `49` status `ready` deltaP `44.572` edge `6.511` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `69.2431` n `49` status `ready` deltaP `40.1042` edge `5.5029` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `21.0822` n `31` status `ready` deltaP `51.0671` edge `1.4164` maxDD `0.0`
- `news_risk_high->equity_24h` score `17.4064` n `49` status `ready` deltaP `42.1415` edge `1.1868` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `12.9168` n `49` status `ready` deltaP `30.6589` edge `0.9255` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `9.4149` n `49` status `ready` deltaP `27.0003` edge `0.6842` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `8.8476` n `31` status `ready` deltaP `28.0537` edge `0.601` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.263` n `49` status `ready` deltaP `41.3513` edge `0.3785` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.6402` n `49` status `ready` deltaP `48.2603` edge `0.1625` maxDD `-0.1373`
- `news_risk_high->unknown_1h` score `5.5689` n `49` status `ready` deltaP `1.5672` edge `0.469` maxDD `-0.5632`
- `news_risk_high->metal_24h` score `5.4117` n `49` status `ready` deltaP `48.8273` edge `0.1297` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `4.8441` n `31` status `ready` deltaP `16.7616` edge `0.3206` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.2886` n `49` status `ready` deltaP `45.4704` edge `0.0732` maxDD `-0.183`
- `news_risk_high->fx_4h` score `2.3761` n `49` status `ready` deltaP `30.2265` edge `0.0146` maxDD `-0.1146`
- `news_risk_high->crypto_major_1h` score `2.293` n `49` status `ready` deltaP `9.3884` edge `0.2569` maxDD `-8.2723`
- `market_context_high->fx_4h` score `1.695` n `31` status `ready` deltaP `21.9316` edge `0.0262` maxDD `-0.1598`
- `news_risk_high->metal_4h` score `1.6763` n `49` status `ready` deltaP `23.5285` edge `0.0178` maxDD `-0.1305`
- `market_context_high->index_4h` score `1.5855` n `31` status `ready` deltaP `19.5712` edge `0.0199` maxDD `-0.1266`
- `market_context_high->equity_4h` score `1.5253` n `31` status `ready` deltaP `15.5832` edge `0.0756` maxDD `-1.8569`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

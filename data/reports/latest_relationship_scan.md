# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T08:07:41.536437+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10244`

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

- `news_risk_high->unknown_24h` score `83.8763` n `49` status `ready` deltaP `3.2986` edge `6.9677` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `80.6126` n `49` status `ready` deltaP `44.9193` edge `6.5299` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `69.4948` n `49` status `ready` deltaP `40.625` edge `5.5204` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `21.267` n `31` status `ready` deltaP `51.0671` edge `1.4318` maxDD `0.0`
- `news_risk_high->equity_24h` score `17.7061` n `49` status `ready` deltaP `42.6623` edge `1.2083` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `13.1016` n `49` status `ready` deltaP `30.6589` edge `0.9409` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `9.5833` n `49` status `ready` deltaP `27.3052` edge `0.6962` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `9.016` n `31` status `ready` deltaP `28.3586` edge `0.613` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.2654` n `49` status `ready` deltaP `41.3513` edge `0.3787` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.7071` n `49` status `ready` deltaP `48.7811` edge `0.1646` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.4453` n `49` status `ready` deltaP `48.8273` edge `0.1325` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `4.8489` n `31` status `ready` deltaP `16.7616` edge `0.321` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.2886` n `49` status `ready` deltaP `45.4704` edge `0.0732` maxDD `-0.183`
- `news_risk_high->fx_4h` score `2.3737` n `49` status `ready` deltaP `30.2265` edge `0.0144` maxDD `-0.1146`
- `news_risk_high->crypto_major_1h` score `2.2978` n `49` status `ready` deltaP `9.3884` edge `0.2573` maxDD `-8.2723`
- `market_context_high->fx_4h` score `1.6926` n `31` status `ready` deltaP `21.9316` edge `0.026` maxDD `-0.1598`
- `news_risk_high->metal_4h` score `1.6109` n `49` status `ready` deltaP `23.0712` edge `0.0154` maxDD `-0.1305`
- `market_context_high->index_4h` score `1.5891` n `31` status `ready` deltaP `19.5712` edge `0.0202` maxDD `-0.1266`
- `market_context_high->equity_4h` score `1.5853` n `31` status `ready` deltaP `15.5832` edge `0.0806` maxDD `-1.8569`
- `news_risk_high->commodity_1h` score `1.3477` n `49` status `ready` deltaP `18.016` edge `0.019` maxDD `-0.1441`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

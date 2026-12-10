# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T08:22:28.945551+00:00`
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

- `news_risk_high->unknown_24h` score `85.9835` n `49` status `ready` deltaP `3.2986` edge `7.1433` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `80.5111` n `49` status `ready` deltaP `44.7457` edge `6.5226` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `69.4041` n `49` status `ready` deltaP `40.4514` edge `5.514` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `21.2034` n `31` status `ready` deltaP `51.0671` edge `1.4265` maxDD `0.0`
- `news_risk_high->equity_24h` score `17.5938` n `49` status `ready` deltaP `42.4887` edge `1.2001` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `13.038` n `49` status `ready` deltaP `30.6589` edge `0.9356` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `9.5219` n `49` status `ready` deltaP `27.1528` edge `0.6921` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `8.9546` n `31` status `ready` deltaP `28.2062` edge `0.6089` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.2654` n `49` status `ready` deltaP `41.3513` edge `0.3787` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.6824` n `49` status `ready` deltaP `48.6075` edge `0.1637` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.4297` n `49` status `ready` deltaP `48.8273` edge `0.1312` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `4.8477` n `31` status `ready` deltaP `16.7616` edge `0.3209` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.2874` n `49` status `ready` deltaP `45.4704` edge `0.0731` maxDD `-0.183`
- `news_risk_high->fx_4h` score `2.3749` n `49` status `ready` deltaP `30.2265` edge `0.0145` maxDD `-0.1146`
- `news_risk_high->crypto_major_1h` score `2.2966` n `49` status `ready` deltaP `9.3884` edge `0.2572` maxDD `-8.2723`
- `market_context_high->fx_4h` score `1.6938` n `31` status `ready` deltaP `21.9316` edge `0.0261` maxDD `-0.1598`
- `news_risk_high->metal_4h` score `1.6291` n `49` status `ready` deltaP `23.2236` edge `0.0159` maxDD `-0.1305`
- `market_context_high->index_4h` score `1.5879` n `31` status `ready` deltaP `19.5712` edge `0.0201` maxDD `-0.1266`
- `market_context_high->equity_4h` score `1.5625` n `31` status `ready` deltaP `15.5832` edge `0.0787` maxDD `-1.8569`
- `news_risk_high->commodity_1h` score `1.3477` n `49` status `ready` deltaP `18.016` edge `0.019` maxDD `-0.1441`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

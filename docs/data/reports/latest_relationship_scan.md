# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T03:22:34.421223+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `104`

- Symbol pattern count: `9295`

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

- `news_risk_high->crypto_major_24h` score `83.4157` n `49` status `ready` deltaP `48.2179` edge `6.7415` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `71.5575` n `49` status `ready` deltaP `43.9236` edge `5.6703` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `22.4681` n `31` status `ready` deltaP `51.9817` edge `1.5258` maxDD `0.0`
- `news_risk_high->equity_24h` score `19.6488` n `49` status `ready` deltaP `45.9609` edge `1.3482` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.3028` n `49` status `ready` deltaP `31.5735` edge `1.0349` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `10.9365` n `49` status `ready` deltaP `29.7442` edge `0.7927` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `10.3692` n `31` status `ready` deltaP `30.7976` edge `0.7095` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.3134` n `49` status `ready` deltaP `41.3513` edge `0.3827` maxDD `-0.5806`
- `news_risk_high->index_24h` score `6.151` n `49` status `ready` deltaP `52.0798` edge `0.1796` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.9483` n `49` status `ready` deltaP `51.605` edge `0.1559` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `5.2507` n `31` status `ready` deltaP `18.1089` edge `0.3455` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.3432` n `49` status `ready` deltaP `45.9277` edge `0.0747` maxDD `-0.183`
- `news_risk_high->crypto_major_1h` score `2.6996` n `49` status `ready` deltaP `10.7357` edge `0.2818` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.3725` n `49` status `ready` deltaP `30.2265` edge `0.0143` maxDD `-0.1146`
- `market_context_high->index_4h` score `1.7033` n `31` status `ready` deltaP `20.6382` edge `0.0226` maxDD `-0.1266`
- `market_context_high->equity_4h` score `1.6919` n `31` status `ready` deltaP `16.3454` edge `0.0844` maxDD `-1.8569`
- `market_context_high->fx_4h` score `1.6914` n `31` status `ready` deltaP `21.9316` edge `0.0259` maxDD `-0.1598`
- `news_risk_high->crypto_alt_1h` score `1.6348` n `49` status `ready` deltaP `6.9534` edge `0.1862` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.5213` n `49` status `ready` deltaP `22.4614` edge `0.012` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.3836` n `49` status `ready` deltaP `18.4651` edge `0.019` maxDD `-0.1441`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

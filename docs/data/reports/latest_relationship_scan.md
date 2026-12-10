# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T08:37:25.848601+00:00`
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

- `news_risk_high->unknown_24h` score `94.1147` n `49` status `ready` deltaP `3.2986` edge `7.8209` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `80.412` n `49` status `ready` deltaP `44.572` edge `6.5155` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `69.3134` n `49` status `ready` deltaP `40.2778` edge `5.5076` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `21.1374` n `31` status `ready` deltaP `51.0671` edge `1.421` maxDD `0.0`
- `news_risk_high->equity_24h` score `17.4911` n `49` status `ready` deltaP `42.3151` edge `1.1927` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `12.972` n `49` status `ready` deltaP `30.6589` edge `0.9301` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `9.4557` n `49` status `ready` deltaP `27.0003` edge `0.6876` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `8.8884` n `31` status `ready` deltaP `28.0537` edge `0.6044` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `7.2642` n `49` status `ready` deltaP `41.3513` edge `0.3786` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.6601` n `49` status `ready` deltaP `48.4339` edge `0.163` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.4177` n `49` status `ready` deltaP `48.8273` edge `0.1302` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `4.8465` n `31` status `ready` deltaP `16.7616` edge `0.3208` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.2862` n `49` status `ready` deltaP `45.4704` edge `0.073` maxDD `-0.183`
- `news_risk_high->unknown_1h` score `2.6793` n `49` status `ready` deltaP `1.5672` edge `0.2282` maxDD `-0.5632`
- `news_risk_high->fx_4h` score `2.3749` n `49` status `ready` deltaP `30.2265` edge `0.0145` maxDD `-0.1146`
- `news_risk_high->crypto_major_1h` score `2.2954` n `49` status `ready` deltaP `9.3884` edge `0.2571` maxDD `-8.2723`
- `market_context_high->fx_4h` score `1.6938` n `31` status `ready` deltaP `21.9316` edge `0.0261` maxDD `-0.1598`
- `news_risk_high->metal_4h` score `1.6509` n `49` status `ready` deltaP `23.3761` edge `0.0167` maxDD `-0.1305`
- `market_context_high->index_4h` score `1.5867` n `31` status `ready` deltaP `19.5712` edge `0.02` maxDD `-0.1266`
- `market_context_high->equity_4h` score `1.5397` n `31` status `ready` deltaP `15.5832` edge `0.0768` maxDD `-1.8569`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

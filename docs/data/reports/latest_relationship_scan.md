# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T09:07:26.561652+00:00`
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

- `market_context_high->unknown_24h` score `855.7955` n `30` status `ready` deltaP `3.2986` edge `71.2943` maxDD `0.0`
- `news_risk_high->unknown_24h` score `110.1923` n `49` status `ready` deltaP `3.2986` edge `9.1607` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `80.2776` n `49` status `ready` deltaP `44.572` edge `6.5043` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `69.1512` n `49` status `ready` deltaP `39.9306` edge `5.4964` maxDD `0.0`
- `market_context_high->equity_24h` score `30.7212` n `30` status `ready` deltaP `48.0903` edge `2.2395` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `30.5863` n `30` status `ready` deltaP `36.5973` edge `2.3119` maxDD `-0.2287`
- `market_context_high->crypto_major_4h` score `21.015` n `31` status `ready` deltaP `51.0671` edge `1.4108` maxDD `0.0`
- `market_context_high->crypto_major_24h` score `18.4821` n `30` status `ready` deltaP `14.0277` edge `1.6933` maxDD `-16.7312`
- `news_risk_high->equity_24h` score `17.3157` n `49` status `ready` deltaP `41.9679` edge `1.1804` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `12.8496` n `49` status `ready` deltaP `30.6589` edge `0.9199` maxDD `-3.2794`
- `news_risk_high->crypto_alt_4h` score `9.3645` n `49` status `ready` deltaP `27.0003` edge `0.68` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `8.7972` n `31` status `ready` deltaP `28.0537` edge `0.5968` maxDD `-2.0577`
- `news_risk_high->unknown_1h` score `8.4645` n `49` status `ready` deltaP `1.5672` edge `0.7103` maxDD `-0.5632`
- `news_risk_high->commodity_24h` score `7.2582` n `49` status `ready` deltaP `41.3513` edge `0.3781` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.6179` n `49` status `ready` deltaP `48.0867` edge `0.1618` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `5.4033` n `49` status `ready` deltaP `48.8273` edge `0.129` maxDD `-0.0059`
- `market_context_high->crypto_major_1h` score `4.8129` n `31` status `ready` deltaP `16.7616` edge `0.318` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.2898` n `49` status `ready` deltaP `45.4704` edge `0.0733` maxDD `-0.183`
- `market_context_high->index_24h` score `3.5651` n `30` status `ready` deltaP `29.5833` edge `0.1386` maxDD `-0.432`
- `news_risk_high->fx_4h` score `2.3761` n `49` status `ready` deltaP `30.2265` edge `0.0146` maxDD `-0.1146`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

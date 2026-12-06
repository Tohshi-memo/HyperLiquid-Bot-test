# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T03:07:23.992689+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `4285`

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

- `market_context_high->unknown_4h` score `968.1167` n `51` status `ready` deltaP `3.6585` edge `80.652` maxDD `0.0`
- `market_context_high->unknown_1h` score `231.6494` n `51` status `ready` deltaP `3.7131` edge `19.288` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `68.302` n `51` status `ready` deltaP `69.9653` edge `5.2254` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `58.6347` n `51` status `ready` deltaP `65.1042` edge `4.4522` maxDD `0.0`
- `market_context_high->equity_24h` score `28.24` n `51` status `ready` deltaP `38.1944` edge `2.0987` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `24.3377` n `51` status `ready` deltaP `49.7998` edge `1.7548` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `18.9872` n `51` status `ready` deltaP `44.1386` edge `1.3458` maxDD `-3.2901`
- `market_context_high->equity_4h` score `8.1059` n `51` status `ready` deltaP `36.2327` edge `0.4618` maxDD `-1.229`
- `market_context_high->index_24h` score `6.3026` n `51` status `ready` deltaP `41.4931` edge `0.2486` maxDD `0.0`
- `market_context_high->commodity_24h` score `6.0296` n `51` status `ready` deltaP `39.4914` edge `0.6021` maxDD `-3.3879`
- `news_risk_high->crypto_alt_4h` score `4.0668` n `44` status `ready` deltaP `24.709` edge `0.5917` maxDD `-14.8033`
- `news_risk_high->fx_4h` score `2.7157` n `44` status `ready` deltaP `32.7605` edge `0.0262` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.6213` n `56` status `ready` deltaP `12.3824` edge `0.2643` maxDD `-8.2723`
- `market_context_high->index_4h` score `2.1637` n `51` status `ready` deltaP `21.8974` edge `0.062` maxDD `-0.214`
- `news_risk_high->crypto_major_4h` score `2.0645` n `44` status `ready` deltaP `14.1492` edge `0.4409` maxDD `-17.6435`
- `market_context_high->crypto_major_1h` score `1.853` n `51` status `ready` deltaP `10.1415` edge `0.2903` maxDD `-6.9613`
- `market_context_high->crypto_alt_1h` score `1.4223` n `51` status `ready` deltaP `7.1328` edge `0.2313` maxDD `-5.387`
- `news_risk_high->commodity_4h` score `0.6136` n `44` status `ready` deltaP `18.5282` edge `0.0137` maxDD `-0.6844`
- `news_risk_high->crypto_alt_1h` score `0.4925` n `56` status `ready` deltaP `0.6202` edge `0.172` maxDD `-6.039`
- `market_context_high->commodity_4h` score `0.3253` n `51` status `ready` deltaP `4.2234` edge `0.0752` maxDD `-1.0997`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

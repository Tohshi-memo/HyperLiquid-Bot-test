# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T19:22:23.215984+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `64`

- Symbol pattern count: `5859`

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

- `market_context_high->unknown_4h` score `726.7745` n `36` status `ready` deltaP `4.1159` edge `60.5371` maxDD `0.0`
- `market_context_high->unknown_1h` score `234.2654` n `36` status `ready` deltaP `2.5282` edge `19.5139` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `62.8785` n `36` status `ready` deltaP `68.5764` edge `4.7827` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `55.7905` n `36` status `ready` deltaP `63.5417` edge `4.2256` maxDD `0.0`
- `market_context_high->equity_24h` score `30.5684` n `36` status `ready` deltaP `41.3194` edge `2.2719` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `25.5013` n `36` status `ready` deltaP `53.4722` edge `1.7737` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `20.2348` n `36` status `ready` deltaP `49.0854` edge `1.359` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `14.721` n `53` status `ready` deltaP `33.6085` edge `1.0659` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `10.9947` n `53` status `ready` deltaP `30.2175` edge `0.7944` maxDD `-3.0365`
- `market_context_high->commodity_24h` score `10.2207` n `36` status `ready` deltaP `27.4306` edge `0.7612` maxDD `-3.3879`
- `market_context_high->equity_4h` score `7.9785` n `36` status `ready` deltaP `37.8895` edge `0.4211` maxDD `-0.0388`
- `market_context_high->index_24h` score `6.8297` n `36` status `ready` deltaP `47.9167` edge `0.2497` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `6.362` n `36` status `ready` deltaP `19.1284` edge `0.4707` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.547` n `36` status `ready` deltaP `17.0326` edge `0.3965` maxDD `-1.8238`
- `news_risk_high->fx_4h` score `3.2592` n `53` status `ready` deltaP `39.4789` edge `0.0267` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `3.1895` n `53` status `ready` deltaP `38.1069` edge `0.036` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.7954` n `53` status `ready` deltaP `11.8433` edge `0.2824` maxDD `-8.2723`
- `market_context_high->commodity_4h` score `2.3837` n `36` status `ready` deltaP `19.8679` edge `0.1091` maxDD `-1.0997`
- `market_context_high->index_4h` score `1.8215` n `36` status `ready` deltaP `18.4451` edge `0.0565` maxDD `-0.214`
- `news_risk_high->crypto_alt_1h` score `1.5109` n `53` status `ready` deltaP `5.9739` edge `0.1824` maxDD `-6.039`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T17:07:27.934545+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9226`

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

- `market_context_high->unknown_24h` score `903.5497` n `48` status `ready` deltaP `3.6458` edge `75.2715` maxDD `0.0`
- `news_risk_high->unknown_4h` score `759.1222` n `39` status `ready` deltaP `1.454` edge `63.2577` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `394.5885` n `48` status `ready` deltaP `9.1463` edge `32.8214` maxDD `0.0`
- `news_risk_high->unknown_24h` score `226.3986` n `37` status `ready` deltaP `-4.4623` edge `18.906` maxDD `-0.1095`
- `market_context_high->unknown_1h` score `167.4361` n `48` status `ready` deltaP `2.9192` edge `13.9406` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `15.1586` n `48` status `ready` deltaP `32.1181` edge `1.1151` maxDD `-2.2802`
- `market_context_high->equity_24h` score `9.3424` n `48` status `ready` deltaP `27.9514` edge `1.0972` maxDD `-5.197`
- `news_risk_high->commodity_24h` score `6.9422` n `37` status `ready` deltaP `40.4561` edge `0.3253` maxDD `-0.3194`
- `market_context_high->crypto_major_24h` score `6.7008` n `48` status `ready` deltaP `19.7916` edge `0.8054` maxDD `-4.5951`
- `market_context_high->fx_4h` score `2.4962` n `48` status `ready` deltaP `30.437` edge `0.0264` maxDD `-0.0372`
- `market_context_high->index_24h` score `2.1528` n `48` status `ready` deltaP `30.0347` edge `0.1003` maxDD `-0.2963`
- `market_context_high->metal_24h` score `2.1358` n `48` status `ready` deltaP `23.2639` edge `0.173` maxDD `-1.6753`
- `market_context_high->metal_4h` score `2.0147` n `48` status `ready` deltaP `18.2927` edge `0.0682` maxDD `-0.1143`
- `news_risk_high->metal_4h` score `1.6561` n `39` status `ready` deltaP `21.3376` edge `0.0299` maxDD `-0.0649`
- `market_context_high->fx_24h` score `1.3768` n `48` status `ready` deltaP `19.0973` edge `0.0246` maxDD `-0.3081`
- `market_context_high->crypto_alt_1h` score `1.2721` n `48` status `ready` deltaP `13.5604` edge `0.0582` maxDD `-2.0741`
- `news_risk_high->fx_4h` score `0.9525` n `39` status `ready` deltaP `16.3345` edge `0.0051` maxDD `-0.1029`
- `news_risk_high->commodity_4h` score `0.8792` n `39` status `ready` deltaP `16.014` edge `0.0391` maxDD `-0.3182`
- `market_context_high->crypto_alt_4h` score `0.8016` n `48` status `ready` deltaP `6.3516` edge `0.1109` maxDD `-3.5821`
- `market_context_high->fx_1h` score `0.6867` n `48` status `ready` deltaP `15.7809` edge `0.0046` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

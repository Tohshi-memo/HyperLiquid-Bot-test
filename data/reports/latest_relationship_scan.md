# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-15T17:07:32.340610+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8637`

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

- `news_risk_high->unknown_4h` score `746.4527` n `39` status `ready` deltaP `2.5211` edge `62.1948` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `724.9931` n `48` status `ready` deltaP `4.5139` edge `60.386` maxDD `0.0`
- `market_context_high->unknown_4h` score `381.9191` n `48` status `ready` deltaP `10.2134` edge `31.7585` maxDD `0.0`
- `market_context_high->unknown_1h` score `165.9408` n `48` status `ready` deltaP `3.3683` edge `13.813` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `22.0747` n `48` status `ready` deltaP `40.1042` edge `1.6382` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `12.631` n `48` status `ready` deltaP `31.25` edge `1.4893` maxDD `-4.5951`
- `market_context_high->equity_24h` score `12.2284` n `48` status `ready` deltaP `36.1111` edge `1.4128` maxDD `-5.197`
- `news_risk_high->commodity_24h` score `5.0602` n `39` status `ready` deltaP `45.3259` edge `0.3728` maxDD `-0.4321`
- `market_context_high->index_24h` score `2.9014` n `48` status `ready` deltaP `39.0625` edge `0.1361` maxDD `-0.2963`
- `market_context_high->metal_24h` score `2.5044` n `48` status `ready` deltaP `23.4375` edge `0.2191` maxDD `-1.6753`
- `market_context_high->crypto_alt_4h` score `2.4786` n `48` status `ready` deltaP `11.5345` edge `0.2161` maxDD `-3.5821`
- `market_context_high->fx_4h` score `2.4086` n `48` status `ready` deltaP `29.5223` edge `0.0252` maxDD `-0.0372`
- `market_context_high->fx_24h` score `2.0252` n `48` status `ready` deltaP `24.6528` edge `0.0416` maxDD `-0.3081`
- `market_context_high->metal_4h` score `1.9017` n `48` status `ready` deltaP `17.2256` edge `0.0659` maxDD `-0.1143`
- `market_context_high->crypto_alt_1h` score `1.7709` n `48` status `ready` deltaP `16.1053` edge `0.0828` maxDD `-2.0741`
- `news_risk_high->metal_4h` score `1.5431` n `39` status `ready` deltaP `20.2705` edge `0.0276` maxDD `-0.0649`
- `news_risk_high->commodity_4h` score `1.0904` n `39` status `ready` deltaP `18.6054` edge `0.0489` maxDD `-0.3182`
- `market_context_high->crypto_major_4h` score `1.0338` n `48` status `ready` deltaP `2.9472` edge `0.3784` maxDD `-13.5743`
- `news_risk_high->fx_4h` score `0.8649` n `39` status `ready` deltaP `15.4198` edge `0.0039` maxDD `-0.1029`
- `market_context_high->fx_1h` score `0.6439` n `48` status `ready` deltaP `15.0324` edge `0.0041` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

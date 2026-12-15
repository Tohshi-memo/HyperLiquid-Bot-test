# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-15T17:37:30.621037+00:00`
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

- `news_risk_high->unknown_4h` score `745.4855` n `39` status `ready` deltaP `2.5211` edge `62.1142` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `723.6983` n `48` status `ready` deltaP `4.5139` edge `60.2781` maxDD `0.0`
- `market_context_high->unknown_4h` score `380.9519` n `48` status `ready` deltaP `10.2134` edge `31.6779` maxDD `0.0`
- `market_context_high->unknown_1h` score `166.1172` n `48` status `ready` deltaP `3.6677` edge `13.8257` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `22.2789` n `48` status `ready` deltaP `40.4514` edge `1.6529` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `12.8683` n `48` status `ready` deltaP `31.5972` edge `1.5174` maxDD `-4.5951`
- `market_context_high->equity_24h` score `12.3206` n `48` status `ready` deltaP `36.4583` edge `1.4223` maxDD `-5.197`
- `news_risk_high->commodity_24h` score `5.0687` n `39` status `ready` deltaP `45.3259` edge `0.3739` maxDD `-0.4321`
- `market_context_high->index_24h` score `2.9281` n `48` status `ready` deltaP `39.4097` edge `0.1372` maxDD `-0.2963`
- `market_context_high->crypto_alt_4h` score `2.5774` n `48` status `ready` deltaP `11.8394` edge `0.2223` maxDD `-3.5821`
- `market_context_high->metal_24h` score `2.5005` n `48` status `ready` deltaP `23.4375` edge `0.2186` maxDD `-1.6753`
- `market_context_high->fx_4h` score `2.4086` n `48` status `ready` deltaP `29.5223` edge `0.0252` maxDD `-0.0372`
- `market_context_high->fx_24h` score `2.018` n `48` status `ready` deltaP `24.6528` edge `0.041` maxDD `-0.3081`
- `market_context_high->metal_4h` score `1.8847` n `48` status `ready` deltaP `17.0732` edge `0.0655` maxDD `-0.1143`
- `market_context_high->crypto_alt_1h` score `1.8585` n `48` status `ready` deltaP `16.4047` edge `0.0881` maxDD `-2.0741`
- `news_risk_high->metal_4h` score `1.5261` n `39` status `ready` deltaP `20.1181` edge `0.0272` maxDD `-0.0649`
- `market_context_high->crypto_major_4h` score `1.1175` n `48` status `ready` deltaP `3.2521` edge `0.3871` maxDD `-13.5743`
- `news_risk_high->commodity_4h` score `1.1148` n `39` status `ready` deltaP `18.9103` edge `0.05` maxDD `-0.3182`
- `news_risk_high->fx_4h` score `0.8649` n `39` status `ready` deltaP `15.4198` edge `0.0039` maxDD `-0.1029`
- `market_context_high->fx_1h` score `0.6353` n `48` status `ready` deltaP `14.8827` edge `0.004` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

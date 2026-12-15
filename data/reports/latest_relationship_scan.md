# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-15T15:52:32.685153+00:00`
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

- `news_risk_high->unknown_4h` score `747.8735` n `39` status `ready` deltaP `2.5211` edge `62.3132` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `726.5459` n `48` status `ready` deltaP `4.5139` edge `60.5154` maxDD `0.0`
- `market_context_high->unknown_4h` score `383.3399` n `48` status `ready` deltaP `10.2134` edge `31.8769` maxDD `0.0`
- `market_context_high->unknown_1h` score `167.7984` n `48` status `ready` deltaP `3.2186` edge `13.9688` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `21.5457` n `48` status `ready` deltaP `39.2361` edge `1.5999` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `11.9853` n `48` status `ready` deltaP `30.3819` edge `1.4123` maxDD `-4.5951`
- `market_context_high->equity_24h` score `11.8978` n `48` status `ready` deltaP `35.243` edge `1.3762` maxDD `-5.197`
- `news_risk_high->commodity_24h` score `5.0453` n `39` status `ready` deltaP `45.3259` edge `0.3709` maxDD `-0.4321`
- `market_context_high->index_24h` score `2.8259` n `48` status `ready` deltaP `38.1944` edge `0.1322` maxDD `-0.2963`
- `market_context_high->metal_24h` score `2.4997` n `48` status `ready` deltaP `23.4375` edge `0.2185` maxDD `-1.6753`
- `market_context_high->fx_4h` score `2.411` n `48` status `ready` deltaP `29.5223` edge `0.0254` maxDD `-0.0372`
- `market_context_high->crypto_alt_4h` score `2.2845` n `48` status `ready` deltaP `10.7723` edge `0.205` maxDD `-3.5821`
- `market_context_high->fx_24h` score `2.036` n `48` status `ready` deltaP `24.6528` edge `0.0425` maxDD `-0.3081`
- `market_context_high->metal_4h` score `1.8883` n `48` status `ready` deltaP `17.0732` edge `0.0658` maxDD `-0.1143`
- `market_context_high->crypto_alt_1h` score `1.7841` n `48` status `ready` deltaP `16.255` edge `0.0829` maxDD `-2.0741`
- `news_risk_high->metal_4h` score `1.5297` n `39` status `ready` deltaP `20.1181` edge `0.0275` maxDD `-0.0649`
- `news_risk_high->commodity_4h` score `1.0375` n `39` status `ready` deltaP `17.8432` edge `0.0472` maxDD `-0.3182`
- `news_risk_high->fx_4h` score `0.8673` n `39` status `ready` deltaP `15.4198` edge `0.0041` maxDD `-0.1029`
- `market_context_high->crypto_major_4h` score `0.8296` n `48` status `ready` deltaP `2.185` edge `0.3573` maxDD `-13.5743`
- `market_context_high->fx_1h` score `0.6602` n `48` status `ready` deltaP `15.3318` edge `0.0042` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

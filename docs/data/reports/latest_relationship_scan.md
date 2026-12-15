# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-15T17:22:35.524170+00:00`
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

- `news_risk_high->unknown_4h` score `745.9667` n `39` status `ready` deltaP `2.5211` edge `62.1543` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `724.3619` n `48` status `ready` deltaP `4.5139` edge `60.3334` maxDD `0.0`
- `market_context_high->unknown_4h` score `381.4331` n `48` status `ready` deltaP `10.2134` edge `31.718` maxDD `0.0`
- `market_context_high->unknown_1h` score `166.0584` n `48` status `ready` deltaP `3.518` edge `13.8218` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `22.1798` n `48` status `ready` deltaP `40.2778` edge `1.6458` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `12.7547` n `48` status `ready` deltaP `31.4236` edge `1.504` maxDD `-4.5951`
- `market_context_high->equity_24h` score `12.2749` n `48` status `ready` deltaP `36.2847` edge `1.4176` maxDD `-5.197`
- `news_risk_high->commodity_24h` score `5.0641` n `39` status `ready` deltaP `45.3259` edge `0.3733` maxDD `-0.4321`
- `market_context_high->index_24h` score `2.9151` n `48` status `ready` deltaP `39.2361` edge `0.1367` maxDD `-0.2963`
- `market_context_high->crypto_alt_4h` score `2.5292` n `48` status `ready` deltaP `11.687` edge `0.2193` maxDD `-3.5821`
- `market_context_high->metal_24h` score `2.5028` n `48` status `ready` deltaP `23.4375` edge `0.2189` maxDD `-1.6753`
- `market_context_high->fx_4h` score `2.4086` n `48` status `ready` deltaP `29.5223` edge `0.0252` maxDD `-0.0372`
- `market_context_high->fx_24h` score `2.0216` n `48` status `ready` deltaP `24.6528` edge `0.0413` maxDD `-0.3081`
- `market_context_high->metal_4h` score `1.9005` n `48` status `ready` deltaP `17.2256` edge `0.0658` maxDD `-0.1143`
- `market_context_high->crypto_alt_1h` score `1.8189` n `48` status `ready` deltaP `16.255` edge `0.0858` maxDD `-2.0741`
- `news_risk_high->metal_4h` score `1.5419` n `39` status `ready` deltaP `20.2705` edge `0.0275` maxDD `-0.0649`
- `news_risk_high->commodity_4h` score `1.1022` n `39` status `ready` deltaP `18.7579` edge `0.0494` maxDD `-0.3182`
- `market_context_high->crypto_major_4h` score `1.0784` n `48` status `ready` deltaP `3.0996` edge `0.3831` maxDD `-13.5743`
- `news_risk_high->fx_4h` score `0.8649` n `39` status `ready` deltaP `15.4198` edge `0.0039` maxDD `-0.1029`
- `market_context_high->fx_1h` score `0.6353` n `48` status `ready` deltaP `14.8827` edge `0.004` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

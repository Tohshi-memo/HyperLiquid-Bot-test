# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-15T16:37:31.987173+00:00`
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

- `news_risk_high->unknown_4h` score `745.8851` n `39` status `ready` deltaP `2.5211` edge `62.1475` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `724.4363` n `48` status `ready` deltaP `4.5139` edge `60.3396` maxDD `0.0`
- `market_context_high->unknown_4h` score `381.3515` n `48` status `ready` deltaP `10.2134` edge `31.7112` maxDD `0.0`
- `market_context_high->unknown_1h` score `164.9592` n `48` status `ready` deltaP `3.2186` edge `13.7322` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `21.8825` n `48` status `ready` deltaP `39.7569` edge `1.6245` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `12.3953` n `48` status `ready` deltaP `30.9027` edge `1.4614` maxDD `-4.5951`
- `market_context_high->equity_24h` score `12.116` n `48` status `ready` deltaP `35.7639` edge `1.4007` maxDD `-5.197`
- `news_risk_high->commodity_24h` score `5.0539` n `39` status `ready` deltaP `45.3259` edge `0.372` maxDD `-0.4321`
- `market_context_high->index_24h` score `2.8732` n `48` status `ready` deltaP `38.7153` edge `0.1348` maxDD `-0.2963`
- `market_context_high->metal_24h` score `2.5044` n `48` status `ready` deltaP `23.4375` edge `0.2191` maxDD `-1.6753`
- `market_context_high->fx_4h` score `2.4098` n `48` status `ready` deltaP `29.5223` edge `0.0253` maxDD `-0.0372`
- `market_context_high->crypto_alt_4h` score `2.3871` n `48` status `ready` deltaP `11.2296` edge `0.2105` maxDD `-3.5821`
- `market_context_high->fx_24h` score `2.03` n `48` status `ready` deltaP `24.6528` edge `0.042` maxDD `-0.3081`
- `market_context_high->metal_4h` score `1.8871` n `48` status `ready` deltaP `17.0732` edge `0.0657` maxDD `-0.1143`
- `market_context_high->crypto_alt_1h` score `1.7218` n `48` status `ready` deltaP `15.8059` edge `0.0807` maxDD `-2.0741`
- `news_risk_high->metal_4h` score `1.5285` n `39` status `ready` deltaP `20.1181` edge `0.0274` maxDD `-0.0649`
- `news_risk_high->commodity_4h` score `1.0683` n `39` status `ready` deltaP `18.3005` edge `0.0481` maxDD `-0.3182`
- `market_context_high->crypto_major_4h` score `0.9462` n `48` status `ready` deltaP `2.6423` edge `0.3692` maxDD `-13.5743`
- `news_risk_high->fx_4h` score `0.8661` n `39` status `ready` deltaP `15.4198` edge `0.004` maxDD `-0.1029`
- `market_context_high->fx_1h` score `0.6602` n `48` status `ready` deltaP `15.3318` edge `0.0042` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

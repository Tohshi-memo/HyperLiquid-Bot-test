# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T07:22:27.469934+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8505`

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

- `news_risk_high->unknown_4h` score `761.9933` n `39` status `ready` deltaP `2.0638` edge `63.4929` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `636.1717` n `35` status `ready` deltaP `4.8611` edge `52.9819` maxDD `0.0`
- `market_context_high->unknown_4h` score `479.3501` n `35` status `ready` deltaP `9.7561` edge `39.8808` maxDD `0.0`
- `market_context_high->unknown_1h` score `249.5237` n `35` status `ready` deltaP `4.29` edge `20.7721` maxDD `-0.231`
- `news_risk_high->unknown_24h` score `51.2943` n `39` status `ready` deltaP `-2.8312` edge `4.3031` maxDD `-0.1095`
- `market_context_high->crypto_alt_24h` score `17.9035` n `35` status `ready` deltaP `35.0496` edge `1.3243` maxDD `-2.2802`
- `market_context_high->equity_24h` score `10.3568` n `35` status `ready` deltaP `39.0129` edge `1.1535` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `9.5849` n `35` status `ready` deltaP `29.1617` edge `1.1127` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `4.9527` n `39` status `ready` deltaP `43.5898` edge `0.3706` maxDD `-0.4321`
- `market_context_high->index_24h` score `3.0577` n `35` status `ready` deltaP `42.2321` edge `0.135` maxDD `-0.2963`
- `market_context_high->fx_4h` score `1.9291` n `35` status `ready` deltaP `25.3136` edge `0.0133` maxDD `-0.0372`
- `market_context_high->commodity_24h` score `1.7006` n `35` status `ready` deltaP `26.6667` edge `0.1658` maxDD `-6.3772`
- `market_context_high->metal_24h` score `1.6686` n `35` status `ready` deltaP `13.125` edge `0.1807` maxDD `-1.6753`
- `news_risk_high->metal_4h` score `1.6569` n `39` status `ready` deltaP `21.0327` edge `0.032` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `1.0546` n `35` status `ready` deltaP `20.6544` edge `0.0401` maxDD `-2.0741`
- `market_context_high->metal_4h` score `1.0288` n `35` status `ready` deltaP `14.9521` edge `0.0544` maxDD `-0.108`
- `news_risk_high->fx_4h` score `1.0259` n `39` status `ready` deltaP `17.4015` edge `0.0041` maxDD `-0.1029`
- `news_risk_high->commodity_4h` score `0.8678` n `39` status `ready` deltaP `15.4042` edge `0.0417` maxDD `-0.3182`
- `market_context_high->fx_24h` score `0.6002` n `35` status `ready` deltaP `11.9246` edge `0.0077` maxDD `-0.3081`
- `news_risk_high->metal_1h` score `0.4353` n `39` status `ready` deltaP `11.0702` edge `0.0077` maxDD `-0.056`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

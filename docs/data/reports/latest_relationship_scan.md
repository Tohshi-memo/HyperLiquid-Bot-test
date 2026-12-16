# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T00:07:42.178751+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8607`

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

- `news_risk_high->unknown_4h` score `748.2149` n `39` status `ready` deltaP `2.0638` edge `62.3447` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `723.9709` n `48` status `ready` deltaP `4.8611` edge `60.2985` maxDD `0.0`
- `market_context_high->unknown_4h` score `383.6813` n `48` status `ready` deltaP `9.7561` edge `31.9084` maxDD `0.0`
- `market_context_high->unknown_1h` score `172.1304` n `48` status `ready` deltaP `3.518` edge `14.3278` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `22.9686` n `48` status `ready` deltaP `42.1875` edge `1.6988` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `14.4476` n `48` status `ready` deltaP `35.7639` edge `1.6921` maxDD `-4.5951`
- `market_context_high->equity_24h` score `13.5915` n `48` status `ready` deltaP `40.7986` edge `1.5563` maxDD `-5.197`
- `news_risk_high->commodity_24h` score `5.1233` n `39` status `ready` deltaP `45.3259` edge `0.3809` maxDD `-0.4321`
- `market_context_high->index_24h` score `3.2523` n `48` status `ready` deltaP `43.2292` edge `0.1533` maxDD `-0.2963`
- `market_context_high->fx_4h` score `2.4708` n `48` status `ready` deltaP `30.2845` edge `0.0253` maxDD `-0.0372`
- `market_context_high->metal_24h` score `2.455` n `48` status `ready` deltaP `22.743` edge `0.2174` maxDD `-1.6753`
- `market_context_high->crypto_alt_4h` score `2.0585` n `48` status `ready` deltaP `9.5528` edge `0.1943` maxDD `-3.5821`
- `market_context_high->fx_24h` score `1.9412` n `48` status `ready` deltaP `24.6528` edge `0.0346` maxDD `-0.3081`
- `market_context_high->crypto_alt_1h` score `1.8117` n `48` status `ready` deltaP `16.255` edge `0.0852` maxDD `-2.0741`
- `market_context_high->metal_4h` score `1.7911` n `48` status `ready` deltaP `16.1585` edge `0.0638` maxDD `-0.1143`
- `news_risk_high->metal_4h` score `1.4325` n `39` status `ready` deltaP `19.2034` edge `0.0255` maxDD `-0.0649`
- `news_risk_high->commodity_4h` score `1.0285` n `39` status `ready` deltaP `17.3859` edge `0.0491` maxDD `-0.3182`
- `news_risk_high->fx_4h` score `0.9271` n `39` status `ready` deltaP `16.182` edge `0.004` maxDD `-0.1029`
- `market_context_high->crypto_major_4h` score `0.8071` n `48` status `ready` deltaP `1.4228` edge `0.3595` maxDD `-13.5743`
- `market_context_high->crypto_major_1h` score `0.6474` n `48` status `ready` deltaP `5.8009` edge `0.1122` maxDD `-2.4297`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

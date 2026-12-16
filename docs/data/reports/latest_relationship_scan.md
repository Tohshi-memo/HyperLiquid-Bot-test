# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T00:22:26.738653+00:00`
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

- `news_risk_high->unknown_4h` score `748.9733` n `39` status `ready` deltaP `2.0638` edge `62.4079` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `726.2125` n `48` status `ready` deltaP `4.8611` edge `60.4853` maxDD `0.0`
- `market_context_high->unknown_4h` score `384.4397` n `48` status `ready` deltaP `9.7561` edge `31.9716` maxDD `0.0`
- `market_context_high->unknown_1h` score `172.6284` n `48` status `ready` deltaP `3.6677` edge `14.3683` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `23.0149` n `48` status `ready` deltaP `42.3611` edge `1.7015` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `14.5174` n `48` status `ready` deltaP `35.9375` edge `1.6999` maxDD `-4.5951`
- `market_context_high->equity_24h` score `13.6769` n `48` status `ready` deltaP `40.9722` edge `1.5661` maxDD `-5.197`
- `news_risk_high->commodity_24h` score `5.1241` n `39` status `ready` deltaP `45.3259` edge `0.381` maxDD `-0.4321`
- `market_context_high->index_24h` score `3.2707` n `48` status `ready` deltaP `43.4028` edge `0.1545` maxDD `-0.2963`
- `market_context_high->metal_24h` score `2.4613` n `48` status `ready` deltaP `22.743` edge `0.2182` maxDD `-1.6753`
- `market_context_high->fx_4h` score `2.4574` n `48` status `ready` deltaP `30.1321` edge `0.0252` maxDD `-0.0372`
- `market_context_high->crypto_alt_4h` score `2.0657` n `48` status `ready` deltaP `9.5528` edge `0.1949` maxDD `-3.5821`
- `market_context_high->fx_24h` score `1.9364` n `48` status `ready` deltaP `24.6528` edge `0.0342` maxDD `-0.3081`
- `market_context_high->crypto_alt_1h` score `1.8129` n `48` status `ready` deltaP `16.255` edge `0.0853` maxDD `-2.0741`
- `market_context_high->metal_4h` score `1.8117` n `48` status `ready` deltaP `16.311` edge `0.0645` maxDD `-0.1143`
- `news_risk_high->metal_4h` score `1.4531` n `39` status `ready` deltaP `19.3559` edge `0.0262` maxDD `-0.0649`
- `news_risk_high->commodity_4h` score `1.0198` n `39` status `ready` deltaP `17.2335` edge `0.049` maxDD `-0.3182`
- `news_risk_high->fx_4h` score `0.9137` n `39` status `ready` deltaP `16.0296` edge `0.0039` maxDD `-0.1029`
- `market_context_high->crypto_major_4h` score `0.8266` n `48` status `ready` deltaP `1.4228` edge `0.362` maxDD `-13.5743`
- `market_context_high->crypto_major_1h` score `0.649` n `48` status `ready` deltaP `5.8009` edge `0.1124` maxDD `-2.4297`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

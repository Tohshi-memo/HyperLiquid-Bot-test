# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T02:07:26.627216+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8559`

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

- `news_risk_high->unknown_4h` score `749.1245` n `39` status `ready` deltaP `2.0638` edge `62.4205` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `742.1173` n `48` status `ready` deltaP `4.8611` edge `61.8107` maxDD `0.0`
- `market_context_high->unknown_4h` score `384.5909` n `48` status `ready` deltaP `9.7561` edge `31.9842` maxDD `0.0`
- `market_context_high->unknown_1h` score `172.4628` n `48` status `ready` deltaP `3.3683` edge `14.3565` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `23.0214` n `48` status `ready` deltaP `42.1875` edge `1.7032` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `14.9051` n `48` status `ready` deltaP `37.1527` edge `1.7415` maxDD `-4.5951`
- `market_context_high->equity_24h` score `14.1122` n `48` status `ready` deltaP `42.1875` edge `1.6138` maxDD `-5.197`
- `news_risk_high->commodity_24h` score `5.085` n `39` status `ready` deltaP `44.9787` edge `0.3783` maxDD `-0.4321`
- `market_context_high->index_24h` score `3.3615` n `48` status `ready` deltaP `44.4444` edge `0.1592` maxDD `-0.2963`
- `market_context_high->metal_24h` score `2.4784` n `48` status `ready` deltaP `22.743` edge `0.2204` maxDD `-1.6753`
- `market_context_high->fx_4h` score `2.3918` n `48` status `ready` deltaP `29.5223` edge `0.0238` maxDD `-0.0372`
- `market_context_high->crypto_alt_4h` score `2.0007` n `48` status `ready` deltaP `9.4004` edge `0.1905` maxDD `-3.5821`
- `market_context_high->metal_4h` score `1.9439` n `48` status `ready` deltaP `17.378` edge `0.0684` maxDD `-0.1143`
- `market_context_high->fx_24h` score `1.8726` n `48` status `ready` deltaP `24.3056` edge `0.0312` maxDD `-0.3081`
- `market_context_high->crypto_alt_1h` score `1.6498` n `48` status `ready` deltaP `15.3568` edge `0.0777` maxDD `-2.0741`
- `news_risk_high->metal_4h` score `1.5853` n `39` status `ready` deltaP `20.4229` edge `0.0301` maxDD `-0.0649`
- `news_risk_high->commodity_4h` score `0.9677` n `39` status `ready` deltaP `16.4713` edge `0.0474` maxDD `-0.3182`
- `market_context_high->crypto_major_4h` score `0.9219` n `48` status `ready` deltaP `1.5752` edge `0.3732` maxDD `-13.5743`
- `news_risk_high->fx_4h` score `0.8481` n `39` status `ready` deltaP `15.4198` edge `0.0025` maxDD `-0.1029`
- `market_context_high->equity_4h` score `0.6532` n `48` status `ready` deltaP `3.5061` edge `0.1374` maxDD `-1.4961`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

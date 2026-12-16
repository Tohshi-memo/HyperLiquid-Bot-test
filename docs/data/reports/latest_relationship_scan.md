# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T03:07:25.565981+00:00`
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

- `market_context_high->unknown_24h` score `751.0501` n `48` status `ready` deltaP `4.8611` edge `62.5551` maxDD `0.0`
- `news_risk_high->unknown_4h` score `748.8749` n `39` status `ready` deltaP `2.0638` edge `62.3997` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `384.3413` n `48` status `ready` deltaP `9.7561` edge `31.9634` maxDD `0.0`
- `market_context_high->unknown_1h` score `172.4029` n `48` status `ready` deltaP `3.0689` edge `14.3535` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `22.9655` n `48` status `ready` deltaP `42.0139` edge `1.6997` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `15.0742` n `48` status `ready` deltaP `37.6736` edge `1.7597` maxDD `-4.5951`
- `market_context_high->equity_24h` score `14.27` n `48` status `ready` deltaP `42.8819` edge `1.6294` maxDD `-5.197`
- `news_risk_high->commodity_24h` score `5.0384` n `39` status `ready` deltaP `44.4578` edge `0.3758` maxDD `-0.4321`
- `market_context_high->index_24h` score `3.3971` n `48` status `ready` deltaP `44.9653` edge `0.1603` maxDD `-0.2963`
- `market_context_high->metal_24h` score `2.4702` n `48` status `ready` deltaP `22.5694` edge `0.2205` maxDD `-1.6753`
- `market_context_high->fx_4h` score `2.3834` n `48` status `ready` deltaP `29.5223` edge `0.0231` maxDD `-0.0372`
- `market_context_high->metal_4h` score `2.0107` n `48` status `ready` deltaP `17.9878` edge `0.0699` maxDD `-0.1143`
- `market_context_high->crypto_alt_4h` score `1.8883` n `48` status `ready` deltaP `8.7906` edge `0.1852` maxDD `-3.5821`
- `market_context_high->fx_24h` score `1.8558` n `48` status `ready` deltaP `24.3056` edge `0.0298` maxDD `-0.3081`
- `news_risk_high->metal_4h` score `1.6521` n `39` status `ready` deltaP `21.0327` edge `0.0316` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `1.5251` n `48` status `ready` deltaP `14.758` edge `0.0713` maxDD `-2.0741`
- `market_context_high->crypto_major_4h` score `0.973` n `48` status `ready` deltaP `2.0326` edge `0.3767` maxDD `-13.5743`
- `news_risk_high->commodity_4h` score `0.9235` n `39` status `ready` deltaP `15.8615` edge `0.0458` maxDD `-0.3182`
- `news_risk_high->fx_4h` score `0.8397` n `39` status `ready` deltaP `15.4198` edge `0.0018` maxDD `-0.1029`
- `market_context_high->equity_4h` score `0.6116` n `48` status `ready` deltaP `3.2012` edge `0.1341` maxDD `-1.4961`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

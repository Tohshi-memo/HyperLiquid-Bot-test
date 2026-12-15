# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-15T20:37:32.968252+00:00`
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

- `news_risk_high->unknown_4h` score `744.0199` n `39` status `ready` deltaP `2.2162` edge `61.9941` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `717.1307` n `48` status `ready` deltaP `4.5139` edge `59.7308` maxDD `0.0`
- `market_context_high->unknown_4h` score `379.4863` n `48` status `ready` deltaP `9.9085` edge `31.5578` maxDD `0.0`
- `market_context_high->unknown_1h` score `168.9455` n `48` status `ready` deltaP `3.9671` edge `14.0594` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `22.5911` n `48` status `ready` deltaP `40.7986` edge `1.6766` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `13.5982` n `48` status `ready` deltaP `33.6805` edge `1.5971` maxDD `-4.5951`
- `market_context_high->equity_24h` score `12.7514` n `48` status `ready` deltaP `38.368` edge `1.4648` maxDD `-5.197`
- `news_risk_high->commodity_24h` score `5.1116` n `39` status `ready` deltaP `45.3259` edge `0.3794` maxDD `-0.4321`
- `market_context_high->index_24h` score `3.0491` n `48` status `ready` deltaP `40.9722` edge `0.1423` maxDD `-0.2963`
- `market_context_high->metal_24h` score `2.4028` n `48` status `ready` deltaP `22.743` edge `0.2107` maxDD `-1.6753`
- `market_context_high->crypto_alt_4h` score `2.3205` n `48` status `ready` deltaP `10.7723` edge `0.208` maxDD `-3.5821`
- `market_context_high->fx_4h` score `2.3148` n `48` status `ready` deltaP `28.4553` edge `0.0245` maxDD `-0.0372`
- `market_context_high->fx_24h` score `1.9772` n `48` status `ready` deltaP `24.6528` edge `0.0376` maxDD `-0.3081`
- `market_context_high->metal_4h` score `1.716` n `48` status `ready` deltaP `15.5488` edge `0.0616` maxDD `-0.1143`
- `market_context_high->crypto_alt_1h` score `1.705` n `48` status `ready` deltaP `15.6562` edge `0.0803` maxDD `-2.0741`
- `news_risk_high->metal_4h` score `1.3574` n `39` status `ready` deltaP `18.5937` edge `0.0233` maxDD `-0.0649`
- `news_risk_high->commodity_4h` score `1.1628` n `39` status `ready` deltaP `19.3676` edge `0.0531` maxDD `-0.3182`
- `market_context_high->crypto_major_4h` score `0.8527` n `48` status `ready` deltaP `1.8801` edge `0.3623` maxDD `-13.5743`
- `news_risk_high->fx_4h` score `0.7712` n `39` status `ready` deltaP `14.3528` edge `0.0032` maxDD `-0.1029`
- `market_context_high->fx_1h` score `0.6275` n `48` status `ready` deltaP `14.733` edge `0.004` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

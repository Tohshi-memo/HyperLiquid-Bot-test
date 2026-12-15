# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-15T20:22:39.231011+00:00`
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

- `news_risk_high->unknown_4h` score `744.0403` n `39` status `ready` deltaP `2.2162` edge `61.9958` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `717.7895` n `48` status `ready` deltaP `4.5139` edge `59.7857` maxDD `0.0`
- `market_context_high->unknown_4h` score `379.5067` n `48` status `ready` deltaP `9.9085` edge `31.5595` maxDD `0.0`
- `market_context_high->unknown_1h` score `168.9419` n `48` status `ready` deltaP `3.9671` edge `14.0591` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `22.5971` n `48` status `ready` deltaP `40.7986` edge `1.6771` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `13.5588` n `48` status `ready` deltaP `33.5069` edge `1.5932` maxDD `-4.5951`
- `market_context_high->equity_24h` score `12.7283` n `48` status `ready` deltaP `38.1944` edge `1.463` maxDD `-5.197`
- `news_risk_high->commodity_24h` score `5.1116` n `39` status `ready` deltaP `45.3259` edge `0.3794` maxDD `-0.4321`
- `market_context_high->index_24h` score `3.0475` n `48` status `ready` deltaP `40.9722` edge `0.1421` maxDD `-0.2963`
- `market_context_high->metal_24h` score `2.4172` n `48` status `ready` deltaP `22.9166` edge `0.2114` maxDD `-1.6753`
- `market_context_high->crypto_alt_4h` score `2.3519` n `48` status `ready` deltaP `10.9248` edge `0.2096` maxDD `-3.5821`
- `market_context_high->fx_4h` score `2.3136` n `48` status `ready` deltaP `28.4553` edge `0.0244` maxDD `-0.0372`
- `market_context_high->fx_24h` score `1.9808` n `48` status `ready` deltaP `24.6528` edge `0.0379` maxDD `-0.3081`
- `market_context_high->metal_4h` score `1.7294` n `48` status `ready` deltaP `15.7012` edge `0.0617` maxDD `-0.1143`
- `market_context_high->crypto_alt_1h` score `1.7026` n `48` status `ready` deltaP `15.6562` edge `0.0801` maxDD `-2.0741`
- `news_risk_high->metal_4h` score `1.3708` n `39` status `ready` deltaP `18.7461` edge `0.0234` maxDD `-0.0649`
- `news_risk_high->commodity_4h` score `1.1715` n `39` status `ready` deltaP `19.5201` edge `0.0532` maxDD `-0.3182`
- `market_context_high->crypto_major_4h` score `0.8848` n `48` status `ready` deltaP `2.0326` edge `0.3654` maxDD `-13.5743`
- `news_risk_high->fx_4h` score `0.77` n `39` status `ready` deltaP `14.3528` edge `0.0031` maxDD `-0.1029`
- `market_context_high->fx_1h` score `0.6353` n `48` status `ready` deltaP `14.8827` edge `0.004` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

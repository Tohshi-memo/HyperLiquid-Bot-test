# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T16:22:40.204048+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8999`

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

- `market_context_high->unknown_24h` score `961.9458` n `33` status `ready` deltaP `3.4722` edge `80.139` maxDD `0.0`
- `news_risk_high->unknown_4h` score `874.5076` n `39` status `ready` deltaP `4.8077` edge `72.8508` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `659.4639` n `39` status `ready` deltaP `-4.2201` edge `54.9932` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `299.377` n `34` status `ready` deltaP `6.6176` edge `24.9192` maxDD `-0.5522`
- `market_context_high->unknown_1h` score `185.9193` n `38` status `ready` deltaP `5.1686` edge `15.478` maxDD `-0.5344`
- `market_context_high->crypto_alt_24h` score `14.9486` n `33` status `ready` deltaP `25.1579` edge `1.144` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `12.2282` n `33` status `ready` deltaP `23.2481` edge `0.9423` maxDD `-4.5951`
- `market_context_high->equity_24h` score `6.6637` n `33` status `ready` deltaP `21.4804` edge `0.4973` maxDD `-5.1486`
- `market_context_high->commodity_24h` score `3.7726` n `33` status `ready` deltaP `37.2791` edge `0.2702` maxDD `-2.1381`
- `market_context_high->metal_24h` score `3.7252` n `33` status `ready` deltaP `25.7418` edge `0.1806` maxDD `-1.6753`
- `market_context_high->index_24h` score `2.9543` n `33` status `ready` deltaP `29.7349` edge `0.0725` maxDD `-0.2963`
- `news_risk_high->commodity_24h` score `2.5456` n `39` status `ready` deltaP `29.3537` edge `0.1569` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.4675` n `38` status `ready` deltaP `26.3788` edge `0.0528` maxDD `-0.8425`
- `market_context_high->commodity_1h` score `1.3086` n `38` status `ready` deltaP `15.7028` edge `0.0268` maxDD `-0.4615`
- `news_risk_high->fx_4h` score `1.208` n `39` status `ready` deltaP `19.0784` edge `0.0081` maxDD `-0.1029`
- `market_context_high->commodity_4h` score `1.1961` n `34` status `ready` deltaP `15.7281` edge `0.0888` maxDD `-0.8915`
- `news_risk_high->metal_4h` score `1.0736` n `39` status `ready` deltaP `17.2217` edge `0.0088` maxDD `-0.0649`
- `news_risk_high->commodity_4h` score `0.4712` n `39` status `ready` deltaP `10.3737` edge `0.0244` maxDD `-0.3182`
- `market_context_high->metal_4h` score `0.4148` n `34` status `ready` deltaP `10.1327` edge `0.015` maxDD `-0.6833`
- `news_risk_high->metal_1h` score `0.2631` n `39` status `ready` deltaP `8.5253` edge `0.0026` maxDD `-0.056`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

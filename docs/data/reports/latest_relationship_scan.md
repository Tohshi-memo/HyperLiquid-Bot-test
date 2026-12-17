# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T14:52:48.854211+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8856`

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

- `market_context_high->unknown_24h` score `961.6842` n `33` status `ready` deltaP `3.4722` edge `80.1172` maxDD `0.0`
- `news_risk_high->unknown_4h` score `874.2974` n `39` status `ready` deltaP `4.6553` edge `72.8343` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `659.2023` n `39` status `ready` deltaP `-4.2201` edge `54.9714` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `321.5166` n `33` status `ready` deltaP `9.3173` edge `26.7372` maxDD `-0.1677`
- `market_context_high->unknown_1h` score `185.7994` n `38` status `ready` deltaP `4.8692` edge `15.47` maxDD `-0.5344`
- `market_context_high->crypto_alt_24h` score `15.9127` n `33` status `ready` deltaP `26.1995` edge `1.2174` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `13.5007` n `33` status `ready` deltaP `24.2898` edge `1.0414` maxDD `-4.5951`
- `market_context_high->equity_24h` score `7.8235` n `33` status `ready` deltaP `22.5221` edge `0.587` maxDD `-5.1486`
- `market_context_high->metal_24h` score `3.9958` n `33` status `ready` deltaP `26.7835` edge `0.1962` maxDD `-1.6753`
- `market_context_high->commodity_24h` score `3.975` n `33` status `ready` deltaP `38.3207` edge `0.2892` maxDD `-2.1381`
- `market_context_high->index_24h` score `3.1469` n `33` status `ready` deltaP `30.7765` edge `0.0816` maxDD `-0.2963`
- `news_risk_high->commodity_24h` score `2.7479` n `39` status `ready` deltaP `30.3953` edge `0.1759` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.5587` n `38` status `ready` deltaP `26.8279` edge `0.0574` maxDD `-0.8425`
- `market_context_high->commodity_1h` score `1.329` n `38` status `ready` deltaP `15.8525` edge `0.0275` maxDD `-0.4615`
- `market_context_high->commodity_4h` score `1.3095` n `33` status `ready` deltaP `17.2949` edge `0.0929` maxDD `-0.8915`
- `news_risk_high->fx_4h` score `1.202` n `39` status `ready` deltaP `19.0784` edge `0.0076` maxDD `-0.1029`
- `news_risk_high->metal_4h` score `1.196` n `39` status `ready` deltaP `18.1364` edge `0.0129` maxDD `-0.0649`
- `market_context_high->metal_4h` score `0.4403` n `33` status `ready` deltaP `9.9779` edge `0.0193` maxDD `-0.6833`
- `news_risk_high->commodity_4h` score `0.439` n `39` status `ready` deltaP `10.0688` edge `0.0223` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.2881` n `39` status `ready` deltaP `8.8247` edge `0.0038` maxDD `-0.056`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

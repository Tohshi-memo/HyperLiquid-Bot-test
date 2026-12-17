# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T15:22:51.583481+00:00`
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

- `market_context_high->unknown_24h` score `961.8246` n `33` status `ready` deltaP `3.4722` edge `80.1289` maxDD `0.0`
- `news_risk_high->unknown_4h` score `874.3862` n `39` status `ready` deltaP `4.6553` edge `72.8417` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `659.3427` n `39` status `ready` deltaP `-4.2201` edge `54.9831` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `321.6054` n `33` status `ready` deltaP `9.3173` edge `26.7446` maxDD `-0.1677`
- `market_context_high->unknown_1h` score `185.8174` n `38` status `ready` deltaP `4.8692` edge `15.4715` maxDD `-0.5344`
- `market_context_high->crypto_alt_24h` score `15.5802` n `33` status `ready` deltaP `25.8523` edge `1.192` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `13.0553` n `33` status `ready` deltaP `23.9426` edge `1.0066` maxDD `-4.5951`
- `market_context_high->equity_24h` score `7.4201` n `33` status `ready` deltaP `22.1749` edge `0.5557` maxDD `-5.1486`
- `market_context_high->metal_24h` score `3.9044` n `33` status `ready` deltaP `26.4363` edge `0.1909` maxDD `-1.6753`
- `market_context_high->commodity_24h` score `3.9008` n `33` status `ready` deltaP `37.9735` edge `0.282` maxDD `-2.1381`
- `market_context_high->index_24h` score `3.0795` n `33` status `ready` deltaP `30.4293` edge `0.0783` maxDD `-0.2963`
- `news_risk_high->commodity_24h` score `2.6737` n `39` status `ready` deltaP `30.0481` edge `0.1687` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.5095` n `38` status `ready` deltaP `26.6782` edge `0.0543` maxDD `-0.8425`
- `market_context_high->commodity_1h` score `1.3242` n `38` status `ready` deltaP `15.8525` edge `0.0271` maxDD `-0.4615`
- `market_context_high->commodity_4h` score `1.3134` n `33` status `ready` deltaP `17.2949` edge `0.0934` maxDD `-0.8915`
- `news_risk_high->fx_4h` score `1.2056` n `39` status `ready` deltaP `19.0784` edge `0.0079` maxDD `-0.1029`
- `news_risk_high->metal_4h` score `1.1524` n `39` status `ready` deltaP `17.8315` edge `0.0113` maxDD `-0.0649`
- `news_risk_high->commodity_4h` score `0.4429` n `39` status `ready` deltaP `10.0688` edge `0.0228` maxDD `-0.3182`
- `market_context_high->metal_4h` score `0.4119` n `33` status `ready` deltaP `9.673` edge `0.0177` maxDD `-0.6833`
- `news_risk_high->metal_1h` score `0.2842` n `39` status `ready` deltaP `8.8247` edge `0.0033` maxDD `-0.056`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

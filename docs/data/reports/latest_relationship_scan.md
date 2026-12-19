# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-19T04:22:33.596495+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5357`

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

- `news_risk_high->unknown_4h` score `933.8516` n `39` status `ready` deltaP `6.9418` edge `77.7819` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `522.5213` n `36` status `ready` deltaP `6.0659` edge `43.503` maxDD `0.0`
- `market_context_high->unknown_1h` score `257.1637` n `37` status `ready` deltaP `6.3886` edge `21.4069` maxDD `-0.5344`
- `news_risk_high->unknown_24h` score `224.7578` n `39` status `ready` deltaP `-1.6264` edge `18.7504` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `51.0603` n `39` status `ready` deltaP `9.7843` edge `4.2069` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `6.7103` n `36` status `ready` deltaP `16.5896` edge `0.5146` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `4.2853` n `36` status `ready` deltaP `15.8771` edge `0.3594` maxDD `-6.9842`
- `market_context_high->metal_24h` score `2.5438` n `36` status `ready` deltaP `22.1307` edge `0.1063` maxDD `-1.6814`
- `market_context_high->crypto_alt_1h` score `2.4981` n `37` status `ready` deltaP `27.1727` edge `0.0481` maxDD `-0.6858`
- `market_context_high->commodity_24h` score `2.4484` n `36` status `ready` deltaP `21.452` edge `0.0987` maxDD `-1.348`
- `market_context_high->index_24h` score `1.9998` n `36` status `ready` deltaP `23.368` edge `0.0354` maxDD `-0.2963`
- `market_context_high->commodity_1h` score `1.3221` n `37` status `ready` deltaP `15.7712` edge `0.0268` maxDD `-0.4077`
- `news_risk_high->metal_4h` score `1.1648` n `39` status `ready` deltaP `18.1364` edge `0.0103` maxDD `-0.0649`
- `market_context_high->equity_24h` score `1.0418` n `36` status `ready` deltaP `19.9066` edge `0.0393` maxDD `-5.1486`
- `news_risk_high->fx_4h` score `0.782` n `39` status `ready` deltaP `14.3528` edge `0.0041` maxDD `-0.1029`
- `market_context_high->commodity_4h` score `0.7616` n `37` status `ready` deltaP `5.6485` edge `0.0581` maxDD `-0.2499`
- `news_risk_high->commodity_24h` score `0.7143` n `39` status `ready` deltaP `20.5973` edge `-0.0195` maxDD `-0.4321`
- `news_risk_high->metal_1h` score `0.2421` n `39` status `ready` deltaP `8.2259` edge `0.0019` maxDD `-0.056`
- `market_context_high->fx_24h` score `-0.1715` n `36` status `ready` deltaP `9.6331` edge `-0.0173` maxDD `-1.1797`
- `market_context_high->equity_4h` score `-0.2165` n `37` status `ready` deltaP `-10.9139` edge `0.1186` maxDD `-1.2215`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

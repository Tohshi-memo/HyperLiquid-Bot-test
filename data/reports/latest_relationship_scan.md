# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T13:22:28.110158+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8838`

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

- `market_context_high->unknown_24h` score `935.2626` n `33` status `ready` deltaP `3.4722` edge `77.9154` maxDD `0.0`
- `news_risk_high->unknown_4h` score `853.8456` n `39` status `ready` deltaP `4.5028` edge `71.131` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `632.7807` n `39` status `ready` deltaP `-4.2201` edge `52.7696` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `301.0648` n `33` status `ready` deltaP `9.1648` edge `25.0339` maxDD `-0.1677`
- `market_context_high->unknown_1h` score `204.6203` n `34` status `ready` deltaP `3.311` edge `17.0488` maxDD `-0.5344`
- `market_context_high->crypto_alt_24h` score `16.6777` n `33` status `ready` deltaP `27.2412` edge `1.2742` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `14.5417` n `33` status `ready` deltaP `25.3315` edge `1.1212` maxDD `-4.5951`
- `market_context_high->equity_24h` score `8.76` n `33` status `ready` deltaP `23.5638` edge `0.6581` maxDD `-5.1486`
- `market_context_high->metal_24h` score `4.2567` n `33` status `ready` deltaP `27.8251` edge `0.211` maxDD `-1.6753`
- `market_context_high->commodity_24h` score `4.1524` n `33` status `ready` deltaP `39.3624` edge `0.305` maxDD `-2.1381`
- `market_context_high->index_24h` score `3.3286` n `33` status `ready` deltaP `31.8182` edge `0.0898` maxDD `-0.2963`
- `news_risk_high->commodity_24h` score `2.9254` n `39` status `ready` deltaP `31.437` edge `0.1917` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.683` n `34` status `ready` deltaP `27.2719` edge `0.0648` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `1.3375` n `39` status `ready` deltaP `19.051` edge `0.0186` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.2811` n `33` status `ready` deltaP `16.8376` edge `0.0923` maxDD `-0.8915`
- `news_risk_high->fx_4h` score `1.179` n `39` status `ready` deltaP `18.9259` edge `0.0067` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `1.1488` n `34` status `ready` deltaP `19.8926` edge `0.0371` maxDD `-0.4615`
- `market_context_high->metal_4h` score `0.5323` n `33` status `ready` deltaP `10.8925` edge `0.025` maxDD `-0.6833`
- `news_risk_high->commodity_4h` score `0.4105` n `39` status `ready` deltaP `9.6115` edge `0.0217` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.3036` n `39` status `ready` deltaP `8.9744` edge `0.0048` maxDD `-0.056`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

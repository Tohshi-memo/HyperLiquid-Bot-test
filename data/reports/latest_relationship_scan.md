# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-19T04:52:31.585148+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5321`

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

- `news_risk_high->unknown_4h` score `933.6164` n `39` status `ready` deltaP `6.9418` edge `77.7623` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `518.1521` n `36` status `ready` deltaP `6.0659` edge `43.1389` maxDD `0.0`
- `market_context_high->unknown_1h` score `257.1326` n `37` status `ready` deltaP `6.2389` edge `21.4053` maxDD `-0.5344`
- `news_risk_high->unknown_24h` score `220.3886` n `39` status `ready` deltaP `-1.6264` edge `18.3863` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `51.0292` n `39` status `ready` deltaP `9.6346` edge `4.2053` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `6.5302` n `36` status `ready` deltaP `16.243` edge `0.5019` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `4.0969` n `36` status `ready` deltaP `15.8771` edge `0.3437` maxDD `-6.9842`
- `market_context_high->metal_24h` score `2.5402` n `36` status `ready` deltaP `22.1307` edge `0.106` maxDD `-1.6814`
- `market_context_high->commodity_24h` score `2.4821` n `36` status `ready` deltaP `21.7986` edge `0.0992` maxDD `-1.348`
- `market_context_high->crypto_alt_1h` score `2.4802` n `37` status `ready` deltaP `27.023` edge `0.0476` maxDD `-0.6858`
- `market_context_high->index_24h` score `1.989` n `36` status `ready` deltaP `23.368` edge `0.0345` maxDD `-0.2963`
- `market_context_high->commodity_1h` score `1.3365` n `37` status `ready` deltaP `15.9209` edge `0.027` maxDD `-0.4077`
- `news_risk_high->metal_4h` score `1.1392` n `39` status `ready` deltaP `17.8315` edge `0.0102` maxDD `-0.0649`
- `market_context_high->equity_24h` score `0.9014` n `36` status `ready` deltaP `19.9066` edge `0.0276` maxDD `-5.1486`
- `market_context_high->commodity_4h` score `0.7616` n `37` status `ready` deltaP `5.6485` edge `0.0581` maxDD `-0.2499`
- `news_risk_high->fx_4h` score `0.7564` n `39` status `ready` deltaP `14.0479` edge `0.004` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `0.7363` n `39` status `ready` deltaP `20.9439` edge `-0.019` maxDD `-0.4321`
- `news_risk_high->metal_1h` score `0.2343` n `39` status `ready` deltaP `8.0762` edge `0.0019` maxDD `-0.056`
- `market_context_high->fx_24h` score `-0.1723` n `36` status `ready` deltaP `9.6331` edge `-0.0174` maxDD `-1.1797`
- `market_context_high->equity_4h` score `-0.2173` n `37` status `ready` deltaP `-10.9139` edge `0.1185` maxDD `-1.2215`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

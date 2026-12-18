# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T19:37:38.141152+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5667`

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

- `news_risk_high->unknown_4h` score `964.4551` n `39` status `ready` deltaP `8.7711` edge `80.32` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `569.3569` n `36` status `ready` deltaP `4.8611` edge `47.414` maxDD `0.0`
- `news_risk_high->unknown_24h` score `271.5934` n `39` status `ready` deltaP `-2.8312` edge `22.6614` maxDD `-0.1125`
- `market_context_high->unknown_1h` score `267.4117` n `36` status `ready` deltaP `6.0878` edge `22.2629` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `52.8747` n `39` status `ready` deltaP `9.934` edge `4.3571` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `8.1677` n `36` status `ready` deltaP `18.5764` edge `0.6228` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `5.5524` n `36` status `ready` deltaP `14.9305` edge `0.4713` maxDD `-6.9842`
- `market_context_high->crypto_alt_1h` score `2.7672` n `36` status `ready` deltaP `28.9754` edge `0.0585` maxDD `-0.6858`
- `market_context_high->equity_24h` score `2.7044` n `36` status `ready` deltaP `20.1389` edge `0.1763` maxDD `-5.1486`
- `market_context_high->index_24h` score `2.5026` n `36` status `ready` deltaP `27.7777` edge `0.0479` maxDD `-0.2963`
- `market_context_high->commodity_24h` score `2.315` n `36` status `ready` deltaP `19.9653` edge `0.0975` maxDD `-1.348`
- `market_context_high->metal_24h` score `2.1491` n `36` status `ready` deltaP `18.5763` edge `0.0971` maxDD `-1.6814`
- `market_context_high->commodity_1h` score `1.3279` n `36` status `ready` deltaP `15.7685` edge `0.0273` maxDD `-0.4077`
- `news_risk_high->metal_4h` score `1.2645` n `39` status `ready` deltaP `19.2034` edge `0.0115` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.0262` n `36` status `ready` deltaP `8.2148` edge `0.0629` maxDD `-0.2387`
- `news_risk_high->fx_4h` score `0.9695` n `39` status `ready` deltaP `16.4869` edge `0.0055` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `0.6277` n `39` status `ready` deltaP `19.1106` edge `-0.0207` maxDD `-0.4321`
- `news_risk_high->metal_1h` score `0.2561` n `39` status `ready` deltaP `8.5253` edge `0.0017` maxDD `-0.056`
- `market_context_high->equity_4h` score `-0.1548` n `36` status `ready` deltaP `-11.1958` edge `0.1284` maxDD `-1.2215`
- `news_risk_high->commodity_4h` score `-0.1873` n `39` status `ready` deltaP `3.514` edge `-0.0143` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

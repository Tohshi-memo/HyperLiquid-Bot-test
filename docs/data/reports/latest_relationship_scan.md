# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T18:52:35.147281+00:00`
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

- `news_risk_high->unknown_4h` score `965.5725` n `39` status `ready` deltaP `8.9236` edge `80.4121` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `569.1616` n `36` status `ready` deltaP `4.3403` edge `47.4012` maxDD `0.0`
- `news_risk_high->unknown_24h` score `271.3982` n `39` status `ready` deltaP `-3.352` edge `22.6486` maxDD `-0.1125`
- `market_context_high->unknown_1h` score `266.8465` n `36` status `ready` deltaP `6.0878` edge `22.2158` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `52.3095` n `39` status `ready` deltaP `9.934` edge `4.31` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `8.2309` n `36` status `ready` deltaP `19.0972` edge `0.6246` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `5.4358` n `36` status `ready` deltaP `14.5833` edge `0.4639` maxDD `-6.9842`
- `market_context_high->crypto_alt_1h` score `2.7923` n `36` status `ready` deltaP `29.1251` edge `0.0596` maxDD `-0.6858`
- `market_context_high->equity_24h` score `2.72` n `36` status `ready` deltaP `20.1389` edge `0.1776` maxDD `-5.1486`
- `market_context_high->index_24h` score `2.5502` n `36` status `ready` deltaP `28.2986` edge `0.0484` maxDD `-0.2963`
- `market_context_high->commodity_24h` score `2.3385` n `36` status `ready` deltaP `20.1389` edge `0.0983` maxDD `-1.348`
- `market_context_high->metal_24h` score `2.0834` n `36` status `ready` deltaP `18.0555` edge `0.0951` maxDD `-1.6814`
- `market_context_high->commodity_1h` score `1.3255` n `36` status `ready` deltaP `15.7685` edge `0.0271` maxDD `-0.4077`
- `news_risk_high->metal_4h` score `1.2717` n `39` status `ready` deltaP `19.2034` edge `0.0121` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.0262` n `36` status `ready` deltaP `8.2148` edge `0.0629` maxDD `-0.2387`
- `news_risk_high->fx_4h` score `0.9829` n `39` status `ready` deltaP `16.6393` edge `0.0056` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `0.6429` n `39` status `ready` deltaP `19.2842` edge `-0.0199` maxDD `-0.4321`
- `news_risk_high->metal_1h` score `0.2398` n `39` status `ready` deltaP `8.2259` edge `0.0016` maxDD `-0.056`
- `market_context_high->equity_4h` score `-0.1204` n `36` status `ready` deltaP `-11.1958` edge `0.1328` maxDD `-1.2215`
- `news_risk_high->commodity_4h` score `-0.1873` n `39` status `ready` deltaP `3.514` edge `-0.0143` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

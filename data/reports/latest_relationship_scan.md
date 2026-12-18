# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T05:37:30.560464+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `6101`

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

- `news_risk_high->unknown_4h` score `945.467` n `39` status `ready` deltaP `5.5699` edge `78.759` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `614.3142` n `31` status `ready` deltaP `3.4722` edge `51.1697` maxDD `0.0`
- `news_risk_high->unknown_24h` score `565.3551` n `39` status `ready` deltaP `-4.2201` edge `47.1508` maxDD `-0.1125`
- `market_context_high->unknown_1h` score `229.1044` n `36` status `ready` deltaP `4.2914` edge `19.0826` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `14.5674` n `39` status `ready` deltaP `8.1376` edge `1.1768` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `9.6027` n `31` status `ready` deltaP `19.5788` edge `0.7357` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `6.7302` n `31` status `ready` deltaP `15.933` edge `0.5329` maxDD `-4.5951`
- `market_context_high->commodity_24h` score `5.3761` n `31` status `ready` deltaP `35.8087` edge `0.2191` maxDD `-0.1186`
- `market_context_high->crypto_alt_1h` score `2.8571` n `36` status `ready` deltaP `29.1251` edge `0.065` maxDD `-0.6858`
- `market_context_high->metal_24h` score `2.7555` n `31` status `ready` deltaP `22.4855` edge `0.1215` maxDD `-1.6753`
- `market_context_high->equity_24h` score `2.5422` n `31` status `ready` deltaP `18.246` edge `0.1754` maxDD `-5.1486`
- `market_context_high->index_24h` score `2.3704` n `31` status `ready` deltaP `27.5202` edge `0.0386` maxDD `-0.2963`
- `market_context_high->commodity_4h` score `1.4875` n `36` status `ready` deltaP `11.416` edge `0.08` maxDD `-0.2387`
- `market_context_high->commodity_1h` score `1.4406` n `36` status `ready` deltaP `16.517` edge `0.0317` maxDD `-0.4077`
- `news_risk_high->commodity_24h` score `1.1447` n `39` status `ready` deltaP `22.4092` edge `0.0236` maxDD `-0.4321`
- `news_risk_high->fx_4h` score `1.0877` n `39` status `ready` deltaP `17.8588` edge `0.0062` maxDD `-0.1029`
- `news_risk_high->metal_4h` score `0.9518` n `39` status `ready` deltaP `16.7644` edge `0.0017` maxDD `-0.0649`
- `news_risk_high->metal_1h` score `0.2195` n `39` status `ready` deltaP `8.2259` edge `-0.001` maxDD `-0.056`
- `news_risk_high->commodity_4h` score `0.1125` n `39` status `ready` deltaP `6.7152` edge `0.0028` maxDD `-0.3182`
- `market_context_high->equity_4h` score `0.0115` n `36` status `ready` deltaP `-10.1288` edge `0.1426` maxDD `-1.2215`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

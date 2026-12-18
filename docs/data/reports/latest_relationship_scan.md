# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T19:52:26.935099+00:00`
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

- `news_risk_high->unknown_4h` score `964.4395` n `39` status `ready` deltaP `8.7711` edge `80.3187` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `569.3972` n `36` status `ready` deltaP `5.0347` edge `47.4162` maxDD `0.0`
- `news_risk_high->unknown_24h` score `271.6337` n `39` status `ready` deltaP `-2.6576` edge `22.6636` maxDD `-0.1125`
- `market_context_high->unknown_1h` score `267.9768` n `36` status `ready` deltaP `6.2375` edge `22.309` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `53.4399` n `39` status `ready` deltaP `10.0837` edge `4.4032` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `8.1641` n `36` status `ready` deltaP `18.5764` edge `0.6225` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `5.6011` n `36` status `ready` deltaP `15.1042` edge `0.4742` maxDD `-6.9842`
- `market_context_high->crypto_alt_1h` score `2.7672` n `36` status `ready` deltaP `28.9754` edge `0.0585` maxDD `-0.6858`
- `market_context_high->equity_24h` score `2.702` n `36` status `ready` deltaP `20.1389` edge `0.1761` maxDD `-5.1486`
- `market_context_high->index_24h` score `2.4863` n `36` status `ready` deltaP `27.6041` edge `0.0477` maxDD `-0.2963`
- `market_context_high->commodity_24h` score `2.2975` n `36` status `ready` deltaP `19.7917` edge `0.0972` maxDD `-1.348`
- `market_context_high->metal_24h` score `2.1726` n `36` status `ready` deltaP `18.75` edge `0.0979` maxDD `-1.6814`
- `market_context_high->commodity_1h` score `1.3279` n `36` status `ready` deltaP `15.7685` edge `0.0273` maxDD `-0.4077`
- `news_risk_high->metal_4h` score `1.2633` n `39` status `ready` deltaP `19.2034` edge `0.0114` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.025` n `36` status `ready` deltaP `8.2148` edge `0.0628` maxDD `-0.2387`
- `news_risk_high->fx_4h` score `0.9561` n `39` status `ready` deltaP `16.3345` edge `0.0054` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `0.6163` n `39` status `ready` deltaP `18.937` edge `-0.021` maxDD `-0.4321`
- `news_risk_high->metal_1h` score `0.2569` n `39` status `ready` deltaP `8.5253` edge `0.0018` maxDD `-0.056`
- `market_context_high->equity_4h` score `-0.1618` n `36` status `ready` deltaP `-11.1958` edge `0.1275` maxDD `-1.2215`
- `news_risk_high->commodity_4h` score `-0.1881` n `39` status `ready` deltaP `3.514` edge `-0.0144` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

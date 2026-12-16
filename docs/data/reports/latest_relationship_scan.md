# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-16T08:37:33.116208+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8499`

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

- `news_risk_high->unknown_4h` score `776.5265` n `39` status `ready` deltaP `2.0638` edge `64.704` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `608.7073` n `30` status `ready` deltaP `4.8611` edge `50.6932` maxDD `0.0`
- `market_context_high->unknown_4h` score `343.8197` n `30` status `ready` deltaP `9.7561` edge `28.5866` maxDD `0.0`
- `market_context_high->unknown_1h` score `244.9278` n `30` status `ready` deltaP `2.3853` edge `20.4018` maxDD `-0.231`
- `news_risk_high->unknown_24h` score `67.0803` n `39` status `ready` deltaP `-2.8312` edge `5.6186` maxDD `-0.1095`
- `market_context_high->crypto_alt_24h` score `9.9122` n `30` status `ready` deltaP `30.7639` edge `1.1317` maxDD `-2.2802`
- `market_context_high->equity_24h` score `8.2502` n `30` status `ready` deltaP `36.6319` edge `0.8993` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `7.8204` n `30` status `ready` deltaP `23.9236` edge `0.9214` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `4.9141` n `39` status `ready` deltaP `43.4162` edge `0.3668` maxDD `-0.4321`
- `market_context_high->commodity_24h` score `3.1076` n `30` status `ready` deltaP `36.4931` edge `0.228` maxDD `-3.8303`
- `market_context_high->index_24h` score `2.8669` n `30` status `ready` deltaP `40.2431` edge `0.1238` maxDD `-0.2963`
- `market_context_high->metal_24h` score `2.1756` n `30` status `ready` deltaP `19.9653` edge `0.1876` maxDD `-1.6753`
- `news_risk_high->metal_4h` score `1.6799` n `39` status `ready` deltaP `21.1851` edge `0.0329` maxDD `-0.0649`
- `market_context_high->fx_4h` score `1.6445` n `30` status `ready` deltaP `22.2662` edge `0.0099` maxDD `-0.0372`
- `market_context_high->crypto_alt_1h` score `1.4009` n `30` status `ready` deltaP `24.7904` edge `0.0497` maxDD `-1.8292`
- `market_context_high->metal_4h` score `1.314` n `30` status `ready` deltaP `19.3902` edge `0.0608` maxDD `-0.0615`
- `news_risk_high->fx_4h` score `1.0929` n `39` status `ready` deltaP `18.1637` edge `0.0046` maxDD `-0.1029`
- `news_risk_high->commodity_4h` score `0.8458` n `39` status `ready` deltaP `15.2518` edge `0.0399` maxDD `-0.3182`
- `market_context_high->fx_24h` score `0.582` n `30` status `ready` deltaP `10.625` edge `0.0058` maxDD `-0.2509`
- `news_risk_high->metal_1h` score `0.4454` n `39` status `ready` deltaP `11.2199` edge `0.008` maxDD `-0.056`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

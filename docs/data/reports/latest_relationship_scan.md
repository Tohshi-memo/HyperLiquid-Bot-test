# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T08:37:40.915265+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10433`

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

- `market_context_high->unknown_24h` score `894.1108` n `48` status `ready` deltaP `3.125` edge `74.4884` maxDD `0.0`
- `news_risk_high->unknown_4h` score `762.1858` n `39` status `ready` deltaP `0.5394` edge `63.5191` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `397.6521` n `48` status `ready` deltaP `8.2317` edge `33.0828` maxDD `0.0`
- `market_context_high->unknown_1h` score `111.0793` n `48` status `ready` deltaP `2.6198` edge `9.2462` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `13.4823` n `48` status `ready` deltaP `26.3889` edge `1.0136` maxDD `-2.2802`
- `market_context_high->equity_24h` score `7.2794` n `48` status `ready` deltaP `23.4375` edge `0.8628` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `6.9946` n `48` status `ready` deltaP `19.0972` edge `0.8477` maxDD `-4.5951`
- `market_context_high->fx_4h` score `2.3818` n `48` status `ready` deltaP `29.2174` edge `0.025` maxDD `-0.0372`
- `market_context_high->metal_4h` score `2.153` n `48` status `ready` deltaP `19.5122` edge `0.0716` maxDD `-0.1143`
- `market_context_high->metal_24h` score `1.9395` n `48` status `ready` deltaP `23.0902` edge `0.149` maxDD `-1.6753`
- `market_context_high->index_24h` score `1.9038` n `48` status `ready` deltaP `26.0417` edge `0.095` maxDD `-0.2963`
- `news_risk_high->metal_4h` score `1.7944` n `39` status `ready` deltaP `22.5571` edge `0.0333` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `1.3525` n `48` status `ready` deltaP `13.8598` edge `0.0629` maxDD `-2.0741`
- `news_risk_high->commodity_4h` score `0.9975` n `39` status `ready` deltaP `16.6237` edge `0.0502` maxDD `-0.3182`
- `market_context_high->fx_24h` score `0.9486` n `48` status `ready` deltaP `14.9306` edge `0.0167` maxDD `-0.3081`
- `market_context_high->crypto_alt_4h` score `0.8492` n `48` status `ready` deltaP `6.0467` edge `0.1169` maxDD `-3.5821`
- `news_risk_high->fx_4h` score `0.8382` n `39` status `ready` deltaP `15.1149` edge `0.0037` maxDD `-0.1029`
- `market_context_high->crypto_major_4h` score `0.7522` n `48` status `ready` deltaP `1.1179` edge `0.3545` maxDD `-13.5743`
- `market_context_high->fx_1h` score `0.6517` n `48` status `ready` deltaP `15.1821` edge `0.0041` maxDD `-0.0747`
- `market_context_high->crypto_major_1h` score `0.557` n `48` status `ready` deltaP `5.0524` edge `0.1056` maxDD `-2.4297`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

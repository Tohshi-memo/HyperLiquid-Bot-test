# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T13:07:29.247723+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8790`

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

- `market_context_high->unknown_24h` score `935.2842` n `33` status `ready` deltaP `3.4722` edge `77.9172` maxDD `0.0`
- `news_risk_high->unknown_4h` score `853.8722` n `39` status `ready` deltaP `4.6553` edge `71.1322` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `632.8023` n `39` status `ready` deltaP `-4.2201` edge `52.7714` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `301.0914` n `33` status `ready` deltaP `9.3173` edge `25.0351` maxDD `-0.1677`
- `market_context_high->unknown_1h` score `216.8728` n `33` status `ready` deltaP `5.8066` edge `18.0532` maxDD `-0.5344`
- `market_context_high->crypto_alt_24h` score `16.7948` n `33` status `ready` deltaP `27.4148` edge `1.2828` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `14.6959` n `33` status `ready` deltaP `25.5051` edge `1.1329` maxDD `-4.5951`
- `market_context_high->equity_24h` score `8.9119` n `33` status `ready` deltaP `23.7374` edge `0.6696` maxDD `-5.1486`
- `market_context_high->metal_24h` score `4.3054` n `33` status `ready` deltaP `27.9988` edge `0.2139` maxDD `-1.6753`
- `market_context_high->commodity_24h` score `4.1793` n `33` status `ready` deltaP `39.536` edge `0.3073` maxDD `-2.1381`
- `market_context_high->index_24h` score `3.3593` n `33` status `ready` deltaP `31.9918` edge `0.0912` maxDD `-0.2963`
- `news_risk_high->commodity_24h` score `2.9523` n `39` status `ready` deltaP `31.6106` edge `0.194` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.6344` n `33` status `ready` deltaP `26.6195` edge `0.0651` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `1.3653` n `39` status `ready` deltaP `19.2034` edge `0.0199` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.2803` n `33` status `ready` deltaP `16.8376` edge `0.0922` maxDD `-0.8915`
- `news_risk_high->fx_4h` score `1.1778` n `39` status `ready` deltaP `18.9259` edge `0.0066` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `1.0877` n `33` status `ready` deltaP `18.9122` edge `0.0358` maxDD `-0.4615`
- `market_context_high->metal_4h` score `0.5504` n `33` status `ready` deltaP `11.0449` edge `0.0263` maxDD `-0.6833`
- `news_risk_high->commodity_4h` score `0.4098` n `39` status `ready` deltaP `9.6115` edge `0.0216` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.3153` n `39` status `ready` deltaP `9.1241` edge `0.0053` maxDD `-0.056`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

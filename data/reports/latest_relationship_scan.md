# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T18:22:33.659785+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9226`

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

- `market_context_high->unknown_24h` score `904.61` n `48` status `ready` deltaP `3.8194` edge `75.3587` maxDD `0.0`
- `news_risk_high->unknown_4h` score `760.2091` n `39` status `ready` deltaP `2.2162` edge `63.3432` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `395.6755` n `48` status `ready` deltaP `9.9085` edge `32.9069` maxDD `0.0`
- `market_context_high->unknown_1h` score `162.9841` n `48` status `ready` deltaP `3.0689` edge `13.5686` maxDD `-0.231`
- `news_risk_high->unknown_24h` score `146.1297` n `39` status `ready` deltaP `-3.8729` edge `12.213` maxDD `-0.1095`
- `market_context_high->crypto_alt_24h` score `15.4777` n `48` status `ready` deltaP `32.9861` edge `1.1359` maxDD `-2.2802`
- `market_context_high->equity_24h` score `9.7705` n `48` status `ready` deltaP `28.8194` edge `1.1463` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `6.7281` n `48` status `ready` deltaP `19.7916` edge `0.8089` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `4.1555` n `39` status `ready` deltaP `36.2981` edge `0.317` maxDD `-0.4321`
- `market_context_high->fx_4h` score `2.5644` n `48` status `ready` deltaP `31.1992` edge `0.027` maxDD `-0.0372`
- `market_context_high->index_24h` score `2.2135` n `48` status `ready` deltaP `30.9028` edge `0.1023` maxDD `-0.2963`
- `market_context_high->metal_24h` score `2.2017` n `48` status `ready` deltaP `23.4375` edge `0.1803` maxDD `-1.6753`
- `market_context_high->metal_4h` score `2.1392` n `48` status `ready` deltaP `19.0549` edge `0.0735` maxDD `-0.1143`
- `news_risk_high->metal_4h` score `1.7806` n `39` status `ready` deltaP `22.0998` edge `0.0352` maxDD `-0.0649`
- `market_context_high->fx_24h` score `1.4714` n `48` status `ready` deltaP `19.9653` edge `0.0267` maxDD `-0.3081`
- `market_context_high->crypto_alt_1h` score `1.4124` n `48` status `ready` deltaP `14.1592` edge `0.0659` maxDD `-2.0741`
- `market_context_high->crypto_alt_4h` score `1.051` n `48` status `ready` deltaP `7.1138` edge `0.1266` maxDD `-3.5821`
- `news_risk_high->fx_4h` score `1.0207` n `39` status `ready` deltaP `17.0967` edge `0.0057` maxDD `-0.1029`
- `news_risk_high->commodity_4h` score `0.8382` n `39` status `ready` deltaP `15.5566` edge `0.0369` maxDD `-0.3182`
- `market_context_high->fx_1h` score `0.7194` n `48` status `ready` deltaP `16.3797` edge `0.0048` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

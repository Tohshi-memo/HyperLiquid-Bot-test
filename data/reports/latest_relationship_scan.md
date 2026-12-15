# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-15T05:22:26.955731+00:00`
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

- `market_context_high->unknown_24h` score `790.93` n `48` status `ready` deltaP `4.3403` edge `65.8819` maxDD `0.0`
- `news_risk_high->unknown_4h` score `750.7057` n `39` status `ready` deltaP `2.6736` edge `62.5482` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `386.1721` n `48` status `ready` deltaP `10.3659` edge `32.1119` maxDD `0.0`
- `market_context_high->unknown_1h` score `166.0057` n `48` status `ready` deltaP `2.9192` edge `13.8214` maxDD `-0.231`
- `news_risk_high->unknown_24h` score `32.4498` n `39` status `ready` deltaP `-3.352` edge `2.7362` maxDD `-0.1095`
- `market_context_high->crypto_alt_24h` score `19.1285` n `48` status `ready` deltaP `38.5417` edge `1.4031` maxDD `-2.2802`
- `market_context_high->equity_24h` score `11.7071` n `48` status `ready` deltaP `34.2014` edge `1.3587` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `8.8575` n `48` status `ready` deltaP `24.6527` edge `1.0495` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `4.77` n `39` status `ready` deltaP `42.8953` edge `0.3518` maxDD `-0.4321`
- `market_context_high->crypto_alt_4h` score `2.6874` n `48` status `ready` deltaP `11.5345` edge `0.2335` maxDD `-3.5821`
- `market_context_high->index_24h` score `2.6874` n `48` status `ready` deltaP `36.8056` edge `0.1237` maxDD `-0.2963`
- `market_context_high->fx_4h` score `2.6205` n `48` status `ready` deltaP `31.9613` edge `0.0266` maxDD `-0.0372`
- `market_context_high->metal_24h` score `2.5033` n `48` status `ready` deltaP `23.6111` edge `0.2178` maxDD `-1.6753`
- `market_context_high->metal_4h` score `2.3008` n `48` status `ready` deltaP `20.5793` edge `0.0768` maxDD `-0.1143`
- `market_context_high->fx_24h` score `2.0108` n `48` status `ready` deltaP `24.6528` edge `0.0404` maxDD `-0.3081`
- `news_risk_high->metal_4h` score `1.9422` n `39` status `ready` deltaP `23.6242` edge `0.0385` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `1.8261` n `48` status `ready` deltaP `16.255` edge `0.0864` maxDD `-2.0741`
- `market_context_high->crypto_major_4h` score `1.1456` n `48` status `ready` deltaP `3.2521` edge `0.3907` maxDD `-13.5743`
- `news_risk_high->fx_4h` score `1.0769` n `39` status `ready` deltaP `17.8588` edge `0.0053` maxDD `-0.1029`
- `news_risk_high->commodity_4h` score `1.0064` n `39` status `ready` deltaP `17.9957` edge `0.0422` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

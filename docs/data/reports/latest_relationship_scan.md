# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-15T04:37:26.755928+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8772`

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

- `market_context_high->unknown_24h` score `805.9108` n `48` status `ready` deltaP `4.3403` edge `67.1303` maxDD `0.0`
- `news_risk_high->unknown_4h` score `750.6889` n `39` status `ready` deltaP `2.6736` edge `62.5468` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `386.1553` n `48` status `ready` deltaP `10.3659` edge `32.1105` maxDD `0.0`
- `market_context_high->unknown_1h` score `161.8945` n `48` status `ready` deltaP `2.9192` edge `13.4788` maxDD `-0.231`
- `news_risk_high->unknown_24h` score `47.4306` n `39` status `ready` deltaP `-3.352` edge `3.9846` maxDD `-0.1095`
- `market_context_high->crypto_alt_24h` score `18.9089` n `48` status `ready` deltaP `38.5417` edge `1.3848` maxDD `-2.2802`
- `market_context_high->equity_24h` score `11.7227` n `48` status `ready` deltaP `34.2014` edge `1.3607` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `8.6984` n `48` status `ready` deltaP `24.6527` edge `1.0291` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `4.7203` n `39` status `ready` deltaP `42.3745` edge `0.3489` maxDD `-0.4321`
- `market_context_high->index_24h` score `2.6811` n `48` status `ready` deltaP `36.8056` edge `0.1229` maxDD `-0.2963`
- `market_context_high->fx_4h` score `2.6265` n `48` status `ready` deltaP `31.9613` edge `0.0271` maxDD `-0.0372`
- `market_context_high->crypto_alt_4h` score `2.6225` n `48` status `ready` deltaP `11.3821` edge `0.2291` maxDD `-3.5821`
- `market_context_high->metal_24h` score `2.4994` n `48` status `ready` deltaP `23.6111` edge `0.2173` maxDD `-1.6753`
- `market_context_high->metal_4h` score `2.3542` n `48` status `ready` deltaP `21.0366` edge `0.0782` maxDD `-0.1143`
- `market_context_high->fx_24h` score `2.0108` n `48` status `ready` deltaP `24.6528` edge `0.0404` maxDD `-0.3081`
- `news_risk_high->metal_4h` score `1.9956` n `39` status `ready` deltaP `24.0815` edge `0.0399` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `1.7793` n `48` status `ready` deltaP `15.9556` edge `0.0845` maxDD `-2.0741`
- `news_risk_high->fx_4h` score `1.0829` n `39` status `ready` deltaP `17.8588` edge `0.0058` maxDD `-0.1029`
- `market_context_high->crypto_major_4h` score `1.0742` n `48` status `ready` deltaP `2.7947` edge `0.3846` maxDD `-13.5743`
- `news_risk_high->commodity_4h` score `1.0017` n `39` status `ready` deltaP `17.9957` edge `0.0416` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

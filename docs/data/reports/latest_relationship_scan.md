# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-15T02:07:33.746700+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8829`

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

- `market_context_high->unknown_24h` score `857.0819` n `48` status `ready` deltaP `4.5139` edge `71.3934` maxDD `0.0`
- `news_risk_high->unknown_4h` score `749.8289` n `39` status `ready` deltaP `2.0638` edge `62.4792` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `385.2953` n `48` status `ready` deltaP `9.7561` edge `32.0429` maxDD `0.0`
- `market_context_high->unknown_1h` score `161.2932` n `48` status `ready` deltaP `3.2186` edge `13.4267` maxDD `-0.231`
- `news_risk_high->unknown_24h` score `98.6017` n `39` status `ready` deltaP `-3.1784` edge `8.2477` maxDD `-0.1095`
- `market_context_high->crypto_alt_24h` score `18.1078` n `48` status `ready` deltaP `38.3681` edge `1.3192` maxDD `-2.2802`
- `market_context_high->equity_24h` score `11.6611` n `48` status `ready` deltaP `34.2014` edge `1.3528` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `8.1522` n `48` status `ready` deltaP `23.9583` edge `0.9637` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `4.5442` n `39` status `ready` deltaP `40.6384` edge `0.3379` maxDD `-0.4321`
- `market_context_high->fx_4h` score `2.6361` n `48` status `ready` deltaP `31.9613` edge `0.0279` maxDD `-0.0372`
- `market_context_high->index_24h` score `2.6228` n `48` status `ready` deltaP `36.2847` edge `0.1189` maxDD `-0.2963`
- `market_context_high->metal_24h` score `2.4861` n `48` status `ready` deltaP `23.6111` edge `0.2156` maxDD `-1.6753`
- `market_context_high->metal_4h` score `2.4742` n `48` status `ready` deltaP `21.9512` edge `0.0821` maxDD `-0.1143`
- `market_context_high->crypto_alt_4h` score `2.2149` n `48` status `ready` deltaP `9.8577` edge `0.2053` maxDD `-3.5821`
- `news_risk_high->metal_4h` score `2.1156` n `39` status `ready` deltaP `24.9961` edge `0.0438` maxDD `-0.0649`
- `market_context_high->fx_24h` score `2.0012` n `48` status `ready` deltaP `24.6528` edge `0.0396` maxDD `-0.3081`
- `market_context_high->crypto_alt_1h` score `1.6966` n `48` status `ready` deltaP `15.3568` edge `0.0816` maxDD `-2.0741`
- `news_risk_high->fx_4h` score `1.0925` n `39` status `ready` deltaP `17.8588` edge `0.0066` maxDD `-0.1029`
- `news_risk_high->commodity_4h` score `0.9054` n `39` status `ready` deltaP `16.6237` edge `0.0384` maxDD `-0.3182`
- `market_context_high->crypto_major_4h` score `0.8532` n `48` status `ready` deltaP `1.5752` edge `0.3644` maxDD `-13.5743`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

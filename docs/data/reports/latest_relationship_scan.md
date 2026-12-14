# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T08:22:32.247294+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11543`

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

- `market_context_high->unknown_24h` score `904.642` n `48` status `ready` deltaP `3.125` edge `75.366` maxDD `0.0`
- `news_risk_high->unknown_4h` score `750.0512` n `39` status `ready` deltaP `0.387` edge `62.5089` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `385.5175` n `48` status `ready` deltaP `8.0793` edge `32.0726` maxDD `0.0`
- `market_context_high->unknown_1h` score `107.663` n `48` status `ready` deltaP `2.4701` edge `8.9625` maxDD `-0.231`
- `market_context_high->crypto_alt_24h` score `13.442` n `48` status `ready` deltaP `26.2153` edge `1.0114` maxDD `-2.2802`
- `market_context_high->equity_24h` score `7.2212` n `48` status `ready` deltaP `23.2639` edge `0.8565` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `7.0079` n `48` status `ready` deltaP `19.0972` edge `0.8494` maxDD `-4.5951`
- `market_context_high->fx_4h` score `2.3818` n `48` status `ready` deltaP `29.2174` edge `0.025` maxDD `-0.0372`
- `market_context_high->metal_4h` score `2.1542` n `48` status `ready` deltaP `19.5122` edge `0.0717` maxDD `-0.1143`
- `market_context_high->metal_24h` score `1.9349` n `48` status `ready` deltaP `23.0902` edge `0.1484` maxDD `-1.6753`
- `market_context_high->index_24h` score `1.894` n `48` status `ready` deltaP `25.8681` edge `0.0949` maxDD `-0.2963`
- `news_risk_high->metal_4h` score `1.7956` n `39` status `ready` deltaP `22.5571` edge `0.0334` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `1.3189` n `48` status `ready` deltaP `13.7101` edge `0.0611` maxDD `-2.0741`
- `news_risk_high->commodity_4h` score `1.0021` n `39` status `ready` deltaP `16.6237` edge `0.0508` maxDD `-0.3182`
- `market_context_high->fx_24h` score `0.9462` n `48` status `ready` deltaP `14.9306` edge `0.0165` maxDD `-0.3081`
- `market_context_high->crypto_alt_4h` score `0.8528` n `48` status `ready` deltaP `6.0467` edge `0.1172` maxDD `-3.5821`
- `news_risk_high->fx_4h` score `0.8382` n `39` status `ready` deltaP `15.1149` edge `0.0037` maxDD `-0.1029`
- `market_context_high->crypto_major_4h` score `0.7593` n `48` status `ready` deltaP `1.1179` edge `0.3554` maxDD `-13.5743`
- `market_context_high->fx_1h` score `0.6524` n `48` status `ready` deltaP `15.1821` edge `0.0042` maxDD `-0.0747`
- `market_context_high->crypto_major_1h` score `0.5289` n `48` status `ready` deltaP `4.9027` edge `0.103` maxDD `-2.4297`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

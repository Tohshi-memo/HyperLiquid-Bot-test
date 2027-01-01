# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-01T13:37:25.321183+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11154`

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

- `news_risk_high->unknown_24h` score `638.8051` n `53` status `ready` deltaP `2.6042` edge `53.2164` maxDD `0.0`
- `risk_on_high->unknown_24h` score `551.5903` n `54` status `ready` deltaP `2.6042` edge `45.9485` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `551.5903` n `54` status `ready` deltaP `2.6042` edge `45.9485` maxDD `0.0`
- `market_context_high->unknown_24h` score `418.9411` n `235` status `ready` deltaP `2.6042` edge `34.8944` maxDD `0.0`
- `risk_on_high->unknown_4h` score `169.8048` n `54` status `ready` deltaP `5.6402` edge `14.1128` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `169.8048` n `54` status `ready` deltaP `5.6402` edge `14.1128` maxDD `0.0`
- `news_risk_high->unknown_4h` score `139.4184` n `53` status `ready` deltaP `5.6402` edge `11.5806` maxDD `0.0`
- `market_context_high->unknown_4h` score `98.4599` n `236` status `ready` deltaP `1.4029` edge `8.2129` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `56.1908` n `56` status `ready` deltaP `-6.6296` edge `4.7483` maxDD `-0.7229`
- `risk_on_high->unknown_1h` score `36.2723` n `54` status `ready` deltaP `-7.291` edge `3.0983` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `36.2723` n `54` status `ready` deltaP `-7.291` edge `3.0983` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `24.1476` n `245` status `ready` deltaP `0.6153` edge `2.0352` maxDD `-1.1601`
- `news_risk_high->equity_24h` score `8.3104` n `53` status `ready` deltaP `45.9021` edge `0.3964` maxDD `-0.1239`
- `risk_on_high->fx_24h` score `6.3541` n `54` status `ready` deltaP `64.0625` edge `0.1157` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.3541` n `54` status `ready` deltaP `64.0625` edge `0.1157` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.7006` n `53` status `ready` deltaP `33.1925` edge `0.1282` maxDD `-0.2877`
- `news_risk_high->crypto_major_24h` score `2.8133` n `53` status `ready` deltaP `17.4955` edge `0.6743` maxDD `-27.4201`
- `risk_on_high->fx_4h` score `1.3335` n `54` status `ready` deltaP `20.1502` edge `0.0129` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.3335` n `54` status `ready` deltaP `20.1502` edge `0.0129` maxDD `-0.2218`
- `news_risk_high->metal_1h` score `0.5993` n `56` status `ready` deltaP `12.9491` edge `0.0141` maxDD `-0.221`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

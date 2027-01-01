# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-01T22:29:41.406557+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11109`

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

- `news_risk_high->unknown_24h` score `689.6269` n `51` status `ready` deltaP `3.6458` edge `57.4446` maxDD `0.0`
- `risk_on_high->unknown_24h` score `640.0609` n `54` status `ready` deltaP `3.6458` edge `53.3141` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `640.0609` n `54` status `ready` deltaP `3.6458` edge `53.3141` maxDD `0.0`
- `market_context_high->unknown_24h` score `507.4117` n `235` status `ready` deltaP `3.6458` edge `42.26` maxDD `0.0`
- `risk_on_high->unknown_4h` score `213.8868` n `54` status `ready` deltaP `5.6402` edge `17.7863` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `213.8868` n `54` status `ready` deltaP `5.6402` edge `17.7863` maxDD `0.0`
- `news_risk_high->unknown_4h` score `147.3012` n `58` status `ready` deltaP `5.6402` edge `12.2375` maxDD `0.0`
- `market_context_high->unknown_4h` score `127.0659` n `245` status `ready` deltaP `1.5586` edge `10.5957` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `61.1852` n `58` status `ready` deltaP `-3.1644` edge `5.1414` maxDD `-0.7229`
- `risk_on_high->unknown_1h` score `45.2952` n `54` status `ready` deltaP `-7.8898` edge `3.8542` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `45.2952` n `54` status `ready` deltaP `-7.8898` edge `3.8542` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `33.1705` n `245` status `ready` deltaP `0.0165` edge `2.7911` maxDD `-1.1601`
- `news_risk_high->equity_24h` score `8.3413` n `51` status `ready` deltaP `45.8537` edge `0.3993` maxDD `-0.1239`
- `risk_on_high->fx_24h` score `6.4693` n `54` status `ready` deltaP `65.2777` edge `0.1172` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.4693` n `54` status `ready` deltaP `65.2777` edge `0.1172` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.9813` n `51` status `ready` deltaP `34.4362` edge `0.1433` maxDD `-0.2877`
- `news_risk_high->crypto_major_24h` score `3.0155` n `51` status `ready` deltaP `16.7382` edge `0.6783` maxDD `-25.9293`
- `risk_on_high->fx_4h` score `1.3128` n `54` status `ready` deltaP `19.8453` edge `0.0132` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.3128` n `54` status `ready` deltaP `19.8453` edge `0.0132` maxDD `-0.2218`
- `news_risk_high->index_1h` score `0.8963` n `58` status `ready` deltaP `13.0446` edge `0.0048` maxDD `-0.0322`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

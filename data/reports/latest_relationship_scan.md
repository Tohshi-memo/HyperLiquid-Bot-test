# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-01T23:22:29.119225+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11120`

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

- `news_risk_high->unknown_24h` score `704.3905` n `49` status `ready` deltaP `3.6458` edge `58.6749` maxDD `0.0`
- `risk_on_high->unknown_24h` score `649.3057` n `54` status `ready` deltaP `3.6458` edge `54.0845` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `649.3057` n `54` status `ready` deltaP `3.6458` edge `54.0845` maxDD `0.0`
- `market_context_high->unknown_24h` score `516.6565` n `235` status `ready` deltaP `3.6458` edge `43.0304` maxDD `0.0`
- `risk_on_high->unknown_4h` score `223.5648` n `54` status `ready` deltaP `5.6402` edge `18.5928` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `223.5648` n `54` status `ready` deltaP `5.6402` edge `18.5928` maxDD `0.0`
- `market_context_high->unknown_4h` score `136.7439` n `245` status `ready` deltaP `1.5586` edge `11.4022` maxDD `-0.3812`
- `news_risk_high->unknown_4h` score `117.1236` n `56` status `ready` deltaP `5.6402` edge `9.7227` maxDD `0.0`
- `risk_on_high->unknown_1h` score `47.7828` n `54` status `ready` deltaP `-7.7401` edge `4.0605` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `47.7828` n `54` status `ready` deltaP `-7.7401` edge `4.0605` maxDD `-1.1601`
- `news_risk_high->unknown_1h` score `40.387` n `56` status `ready` deltaP `-3.5073` edge `3.4105` maxDD `-0.7229`
- `market_context_high->unknown_1h` score `35.6581` n `245` status `ready` deltaP `0.1662` edge `2.9974` maxDD `-1.1601`
- `news_risk_high->equity_24h` score `8.7285` n `49` status `ready` deltaP `47.8281` edge `0.4184` maxDD `-0.1239`
- `risk_on_high->fx_24h` score `6.4717` n `54` status `ready` deltaP `65.2777` edge `0.1174` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.4717` n `54` status `ready` deltaP `65.2777` edge `0.1174` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `4.4935` n `49` status `ready` deltaP `37.7976` edge `0.1543` maxDD `-0.2129`
- `news_risk_high->crypto_major_24h` score `4.2574` n `49` status `ready` deltaP `19.2992` edge `0.7703` maxDD `-22.5845`
- `risk_on_high->fx_4h` score `1.3651` n `54` status `ready` deltaP `20.455` edge `0.0135` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.3651` n `54` status `ready` deltaP `20.455` edge `0.0135` maxDD `-0.2218`
- `news_risk_high->index_1h` score `0.9537` n `56` status `ready` deltaP `13.6869` edge `0.0053` maxDD `-0.0322`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

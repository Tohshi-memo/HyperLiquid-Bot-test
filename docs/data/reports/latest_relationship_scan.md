# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T03:22:26.136627+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11058`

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

- `news_risk_high->unknown_24h` score `854.0809` n `33` status `ready` deltaP `3.6458` edge `71.1491` maxDD `0.0`
- `risk_on_high->unknown_24h` score `683.2129` n `54` status `ready` deltaP `3.6458` edge `56.9101` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `683.2129` n `54` status `ready` deltaP `3.6458` edge `56.9101` maxDD `0.0`
- `market_context_high->unknown_24h` score `550.5637` n `235` status `ready` deltaP `3.6458` edge `45.856` maxDD `0.0`
- `risk_on_high->unknown_4h` score `230.55` n `54` status `ready` deltaP `5.6402` edge `19.1749` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `230.55` n `54` status `ready` deltaP `5.6402` edge `19.1749` maxDD `0.0`
- `news_risk_high->unknown_4h` score `160.2492` n `40` status `ready` deltaP `5.6402` edge `13.3165` maxDD `0.0`
- `market_context_high->unknown_4h` score `143.7291` n `245` status `ready` deltaP `1.5586` edge `11.9843` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `80.5207` n `40` status `ready` deltaP `-6.8713` edge `6.7774` maxDD `-0.7229`
- `risk_on_high->unknown_1h` score `46.1592` n `54` status `ready` deltaP `-7.8898` edge `3.9262` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `46.1592` n `54` status `ready` deltaP `-7.8898` edge `3.9262` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `34.0345` n `245` status `ready` deltaP `0.0165` edge `2.8631` maxDD `-1.1601`
- `news_risk_high->crypto_major_24h` score `24.3973` n `33` status `ready` deltaP `50.9628` edge `1.7176` maxDD `-1.6059`
- `news_risk_high->equity_24h` score `9.99` n `33` status `ready` deltaP `48.6269` edge `0.5182` maxDD `-0.1239`
- `news_risk_high->crypto_alt_24h` score `9.3465` n `33` status `ready` deltaP `19.4287` edge `1.1527` maxDD `-3.7168`
- `news_risk_high->metal_24h` score `7.5593` n `33` status `ready` deltaP `53.6458` edge `0.2723` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `7.0796` n `40` status `ready` deltaP `30.2134` edge `0.4239` maxDD `-1.495`
- `risk_on_high->fx_24h` score `6.5356` n `54` status `ready` deltaP `65.9722` edge `0.1181` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.5356` n `54` status `ready` deltaP `65.9722` edge `0.1181` maxDD `-0.0622`
- `news_risk_high->crypto_alt_4h` score `3.2708` n `40` status `ready` deltaP `15.4573` edge `0.3903` maxDD `-3.5881`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-30T19:37:33.976741+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `13121`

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

- `risk_on_high->unknown_24h` score `413.0638` n `54` status `ready` deltaP `0.8681` edge `34.4162` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `413.0638` n `54` status `ready` deltaP `0.8681` edge `34.4162` maxDD `0.0`
- `news_risk_high->unknown_24h` score `407.1562` n `74` status `ready` deltaP `0.8681` edge `33.9239` maxDD `0.0`
- `market_context_high->unknown_24h` score `278.7874` n `238` status `ready` deltaP `0.8681` edge `23.2265` maxDD `0.0`
- `risk_on_high->unknown_4h` score `97.566` n `54` status `ready` deltaP `7.4695` edge `8.0807` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `97.566` n `54` status `ready` deltaP `7.4695` edge `8.0807` maxDD `0.0`
- `market_context_high->unknown_4h` score `81.7518` n `243` status `ready` deltaP `2.9428` edge `6.8103` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `35.2116` n `83` status `ready` deltaP `-5.6543` edge `2.9996` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `4.6837` n `54` status `ready` deltaP `47.743` edge `0.0853` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `4.6837` n `54` status `ready` deltaP `47.743` edge `0.0853` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.668` n `74` status `ready` deltaP `35.7545` edge `0.1084` maxDD `-0.2877`
- `news_risk_high->commodity_24h` score `1.8476` n `74` status `ready` deltaP `25.0891` edge `0.2979` maxDD `-3.596`
- `news_risk_high->equity_24h` score `1.4443` n `74` status `ready` deltaP `12.2748` edge `0.3334` maxDD `-8.4057`
- `risk_on_high->fx_4h` score `0.9843` n `54` status `ready` deltaP `16.3392` edge `0.0092` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `0.9843` n `54` status `ready` deltaP `16.3392` edge `0.0092` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `0.9686` n `83` status `ready` deltaP `16.0098` edge `0.0182` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.5806` n `83` status `ready` deltaP `12.5153` edge `0.0146` maxDD `-0.221`
- `news_risk_high->crypto_alt_1h` score `0.2341` n `83` status `ready` deltaP `3.775` edge `0.0929` maxDD `-3.8849`
- `news_risk_high->crypto_major_1h` score `0.2191` n `83` status `ready` deltaP `4.9798` edge `0.0801` maxDD `-5.2699`
- `news_risk_high->fx_1h` score `0.1855` n `83` status `ready` deltaP `7.6744` edge `0.0002` maxDD `-0.2065`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

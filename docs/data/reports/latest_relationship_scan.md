# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-01T07:07:37.223272+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11382`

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

- `news_risk_high->unknown_24h` score `513.6813` n `66` status `ready` deltaP `0.5208` edge `42.8033` maxDD `0.0`
- `risk_on_high->unknown_24h` score `499.6689` n `54` status `ready` deltaP `0.5208` edge `41.6356` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `499.6689` n `54` status `ready` deltaP `0.5208` edge `41.6356` maxDD `0.0`
- `market_context_high->unknown_24h` score `367.0197` n `235` status `ready` deltaP `0.5208` edge `30.5815` maxDD `0.0`
- `risk_on_high->unknown_4h` score `173.5992` n `54` status `ready` deltaP `5.6402` edge `14.429` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `173.5992` n `54` status `ready` deltaP `5.6402` edge `14.429` maxDD `0.0`
- `news_risk_high->unknown_1h` score `105.5362` n `66` status `ready` deltaP `-9.2361` edge `8.8788` maxDD `-0.8035`
- `market_context_high->unknown_4h` score `104.2172` n `235` status `ready` deltaP `1.3849` edge `8.6928` maxDD `-0.3812`
- `news_risk_high->unknown_4h` score `59.6217` n `66` status `ready` deltaP `2.6099` edge `4.9675` maxDD `-0.6475`
- `risk_on_high->unknown_1h` score `28.7038` n `54` status `ready` deltaP `-6.5425` edge `2.4626` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `28.7038` n `54` status `ready` deltaP `-6.5425` edge `2.4626` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `21.893` n `235` status `ready` deltaP `1.3377` edge `1.8425` maxDD `-1.1601`
- `risk_on_high->fx_24h` score `6.1181` n `54` status `ready` deltaP `61.4583` edge `0.1134` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.1181` n `54` status `ready` deltaP `61.4583` edge `0.1134` maxDD `-0.0622`
- `news_risk_high->equity_24h` score `4.2989` n `66` status `ready` deltaP `27.3201` edge `0.2666` maxDD `-2.9059`
- `news_risk_high->metal_24h` score `3.5854` n `66` status `ready` deltaP `36.5372` edge `0.0963` maxDD `-0.2877`
- `risk_on_high->fx_4h` score `1.3517` n `54` status `ready` deltaP `20.3026` edge `0.0134` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.3517` n `54` status `ready` deltaP `20.3026` edge `0.0134` maxDD `-0.2218`
- `news_risk_high->metal_1h` score `0.8223` n `66` status `ready` deltaP `17.4333` edge `0.0128` maxDD `-0.221`
- `news_risk_high->crypto_alt_1h` score `0.5154` n `66` status `ready` deltaP `3.797` edge `0.1162` maxDD `-3.8849`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

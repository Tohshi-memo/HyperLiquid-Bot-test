# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-01T05:37:29.033735+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11487`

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

- `news_risk_high->unknown_24h` score `507.7413` n `72` status `ready` deltaP `0.5208` edge `42.3083` maxDD `0.0`
- `risk_on_high->unknown_24h` score `483.4629` n `54` status `ready` deltaP `0.5208` edge `40.2851` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `483.4629` n `54` status `ready` deltaP `0.5208` edge `40.2851` maxDD `0.0`
- `market_context_high->unknown_24h` score `350.8137` n `235` status `ready` deltaP `0.5208` edge `29.231` maxDD `0.0`
- `risk_on_high->unknown_4h` score `171.2628` n `54` status `ready` deltaP `5.6402` edge `14.2343` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `171.2628` n `54` status `ready` deltaP `5.6402` edge `14.2343` maxDD `0.0`
- `market_context_high->unknown_4h` score `101.8808` n `235` status `ready` deltaP `1.3849` edge `8.4981` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `89.4141` n `72` status `ready` deltaP `-7.7678` edge `7.5255` maxDD `-0.8035`
- `news_risk_high->unknown_4h` score `45.4207` n `72` status `ready` deltaP `2.8624` edge `3.7824` maxDD `-0.6475`
- `risk_on_high->unknown_1h` score `28.4218` n `54` status `ready` deltaP `-6.8419` edge `2.4411` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `28.4218` n `54` status `ready` deltaP `-6.8419` edge `2.4411` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `21.611` n `235` status `ready` deltaP `1.0383` edge `1.821` maxDD `-1.1601`
- `risk_on_high->fx_24h` score `6.1181` n `54` status `ready` deltaP `61.4583` edge `0.1134` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.1181` n `54` status `ready` deltaP `61.4583` edge `0.1134` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.4732` n `72` status `ready` deltaP `36.9792` edge `0.084` maxDD `-0.2877`
- `news_risk_high->equity_24h` score `1.6457` n `72` status `ready` deltaP `21.0069` edge `0.2116` maxDD `-4.9189`
- `risk_on_high->fx_4h` score `1.3006` n `54` status `ready` deltaP `19.6928` edge `0.0132` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.3006` n `54` status `ready` deltaP `19.6928` edge `0.0132` maxDD `-0.2218`
- `news_risk_high->metal_1h` score `0.7326` n `72` status `ready` deltaP `15.9182` edge `0.0114` maxDD `-0.221`
- `news_risk_high->crypto_major_1h` score `0.6859` n `72` status `ready` deltaP `6.9444` edge `0.1059` maxDD `-5.2699`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

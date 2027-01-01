# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-01T05:22:24.788099+00:00`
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

- `news_risk_high->unknown_24h` score `489.4113` n `73` status `ready` deltaP `0.5208` edge `40.7808` maxDD `0.0`
- `risk_on_high->unknown_24h` score `483.2577` n `54` status `ready` deltaP `0.5208` edge `40.268` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `483.2577` n `54` status `ready` deltaP `0.5208` edge `40.268` maxDD `0.0`
- `market_context_high->unknown_24h` score `350.6085` n `235` status `ready` deltaP `0.5208` edge `29.2139` maxDD `0.0`
- `risk_on_high->unknown_4h` score `170.9436` n `54` status `ready` deltaP `5.6402` edge `14.2077` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `170.9436` n `54` status `ready` deltaP `5.6402` edge `14.2077` maxDD `0.0`
- `market_context_high->unknown_4h` score `101.5616` n `235` status `ready` deltaP `1.3849` edge `8.4715` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `86.8866` n `73` status `ready` deltaP `-7.5015` edge `7.3131` maxDD `-0.8035`
- `news_risk_high->unknown_4h` score `42.5137` n `73` status `ready` deltaP `2.9005` edge `3.5399` maxDD `-0.6475`
- `risk_on_high->unknown_1h` score `28.3918` n `54` status `ready` deltaP `-6.8419` edge `2.4386` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `28.3918` n `54` status `ready` deltaP `-6.8419` edge `2.4386` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `21.581` n `235` status `ready` deltaP `1.0383` edge `1.8185` maxDD `-1.1601`
- `risk_on_high->fx_24h` score `6.1181` n `54` status `ready` deltaP `61.4583` edge `0.1134` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.1181` n `54` status `ready` deltaP `61.4583` edge `0.1134` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.4653` n `73` status `ready` deltaP `37.1504` edge `0.0822` maxDD `-0.2877`
- `news_risk_high->equity_24h` score `1.4543` n `73` status `ready` deltaP `20.0557` edge `0.2024` maxDD `-5.3062`
- `risk_on_high->fx_4h` score `1.3006` n `54` status `ready` deltaP `19.6928` edge `0.0132` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.3006` n `54` status `ready` deltaP `19.6928` edge `0.0132` maxDD `-0.2218`
- `news_risk_high->metal_1h` score `0.7486` n `73` status `ready` deltaP `16.2251` edge `0.0114` maxDD `-0.221`
- `news_risk_high->crypto_major_1h` score `0.7379` n `73` status `ready` deltaP `7.3845` edge `0.1073` maxDD `-5.2699`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

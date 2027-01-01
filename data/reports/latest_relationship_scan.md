# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-01T05:07:32.593128+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11517`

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

- `risk_on_high->unknown_24h` score `483.0429` n `54` status `ready` deltaP `0.5208` edge `40.2501` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `483.0429` n `54` status `ready` deltaP `0.5208` edge `40.2501` maxDD `0.0`
- `news_risk_high->unknown_24h` score `471.5697` n `74` status `ready` deltaP `0.5208` edge `39.294` maxDD `0.0`
- `market_context_high->unknown_24h` score `350.3937` n `235` status `ready` deltaP `0.5208` edge `29.196` maxDD `0.0`
- `risk_on_high->unknown_4h` score `170.622` n `54` status `ready` deltaP `5.6402` edge `14.1809` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `170.622` n `54` status `ready` deltaP `5.6402` edge `14.1809` maxDD `0.0`
- `market_context_high->unknown_4h` score `101.24` n `235` status `ready` deltaP `1.3849` edge `8.4447` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `84.2865` n `74` status `ready` deltaP `-7.392` edge `7.0957` maxDD `-0.8035`
- `news_risk_high->unknown_4h` score `39.7435` n `74` status `ready` deltaP `2.9375` edge `3.3088` maxDD `-0.6475`
- `risk_on_high->unknown_1h` score `28.3607` n `54` status `ready` deltaP `-6.9916` edge `2.437` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `28.3607` n `54` status `ready` deltaP `-6.9916` edge `2.437` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `21.5499` n `235` status `ready` deltaP `0.8886` edge `1.8169` maxDD `-1.1601`
- `risk_on_high->fx_24h` score `6.103` n `54` status `ready` deltaP `61.2847` edge `0.1133` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.103` n `54` status `ready` deltaP `61.2847` edge `0.1133` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.4431` n `74` status `ready` deltaP `37.1434` edge `0.0804` maxDD `-0.2877`
- `risk_on_high->fx_4h` score `1.3006` n `54` status `ready` deltaP `19.6928` edge `0.0132` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.3006` n `54` status `ready` deltaP `19.6928` edge `0.0132` maxDD `-0.2218`
- `news_risk_high->equity_24h` score `1.2766` n `74` status `ready` deltaP `19.1301` edge `0.1941` maxDD `-5.6372`
- `news_risk_high->crypto_major_1h` score `0.7778` n `74` status `ready` deltaP `7.8087` edge `0.1078` maxDD `-5.2699`
- `news_risk_high->metal_1h` score `0.7709` n `74` status `ready` deltaP `16.6694` edge `0.0113` maxDD `-0.221`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

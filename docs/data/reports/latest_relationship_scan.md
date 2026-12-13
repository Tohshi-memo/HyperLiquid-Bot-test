# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-13T02:37:37.576443+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9872`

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

- `market_context_high->unknown_24h` score `929.9202` n `33` status `ready` deltaP `2.2569` edge `77.4783` maxDD `0.0`
- `market_context_high->unknown_4h` score `186.675` n `52` status `ready` deltaP `4.4793` edge `15.5369` maxDD `-0.5073`
- `market_context_high->equity_24h` score `28.661` n `33` status `ready` deltaP `40.2778` edge `2.1199` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `15.5918` n `33` status `ready` deltaP `36.7266` edge `1.0615` maxDD `-0.2287`
- `market_context_high->crypto_major_24h` score `6.1416` n `33` status `ready` deltaP `14.9306` edge `0.6589` maxDD `-16.7312`
- `market_context_high->crypto_alt_4h` score `3.3257` n `52` status `ready` deltaP `15.3846` edge `0.2253` maxDD `-2.0577`
- `market_context_high->index_24h` score `2.8926` n `33` status `ready` deltaP `21.4173` edge `0.137` maxDD `-0.432`
- `market_context_high->crypto_major_4h` score `2.8172` n `52` status `ready` deltaP `10.7763` edge `0.4959` maxDD `-10.5245`
- `market_context_high->fx_24h` score `2.8007` n `33` status `ready` deltaP `34.0909` edge `0.0433` maxDD `-0.3081`
- `market_context_high->metal_4h` score `2.1808` n `52` status `ready` deltaP `21.2476` edge `0.0607` maxDD `-0.3158`
- `market_context_high->fx_4h` score `2.0565` n `52` status `ready` deltaP `27.1107` edge `0.0218` maxDD `-0.1598`
- `market_context_high->metal_24h` score `1.7766` n `33` status `ready` deltaP `12.9735` edge `0.1883` maxDD `-1.0949`
- `market_context_high->crypto_alt_1h` score `0.8925` n `52` status `ready` deltaP `8.4408` edge `0.0607` maxDD `-2.0741`
- `market_context_high->crypto_major_1h` score `0.3837` n `52` status `ready` deltaP `1.7504` edge `0.1054` maxDD `-2.4297`
- `market_context_high->commodity_1h` score `0.2787` n `52` status `ready` deltaP `14.1524` edge `0.0011` maxDD `-1.4446`
- `market_context_high->fx_1h` score `0.2097` n `52` status `ready` deltaP `9.6154` edge `0.0019` maxDD `-0.1294`
- `market_context_high->metal_1h` score `-0.5819` n `52` status `ready` deltaP `-4.445` edge `0.0016` maxDD `-1.0585`
- `market_context_high->index_4h` score `-0.7696` n `52` status `ready` deltaP `-0.1877` edge `0.0072` maxDD `-0.2734`
- `market_context_high->equity_4h` score `-1.1519` n `52` status `ready` deltaP `-2.9316` edge `0.0051` maxDD `-1.8569`
- `market_context_high->index_1h` score `-1.8884` n `52` status `ready` deltaP `-14.4864` edge `-0.0033` maxDD `-0.2659`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

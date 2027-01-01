# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-01T08:37:44.303601+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10698`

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

- `risk_on_high->unknown_24h` score `517.1956` n `54` status `ready` deltaP `0.6944` edge `43.095` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `517.1956` n `54` status `ready` deltaP `0.6944` edge `43.095` maxDD `0.0`
- `news_risk_high->unknown_24h` score `479.86` n `61` status `ready` deltaP `0.6944` edge `39.9837` maxDD `0.0`
- `market_context_high->unknown_24h` score `384.5464` n `235` status `ready` deltaP `0.6944` edge `32.0409` maxDD `0.0`
- `risk_on_high->unknown_4h` score `170.6388` n `54` status `ready` deltaP `5.6402` edge `14.1823` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `170.6388` n `54` status `ready` deltaP `5.6402` edge `14.1823` maxDD `0.0`
- `market_context_high->unknown_4h` score `101.2568` n `235` status `ready` deltaP `1.3849` edge `8.4461` maxDD `-0.3812`
- `news_risk_high->unknown_4h` score `77.4818` n `61` status `ready` deltaP `2.3615` edge `6.4575` maxDD `-0.6475`
- `news_risk_high->unknown_1h` score `42.7979` n `61` status `ready` deltaP `-11.1245` edge `3.6632` maxDD `-0.8035`
- `risk_on_high->unknown_1h` score `36.547` n `54` status `ready` deltaP `-6.6922` edge `3.1172` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `36.547` n `54` status `ready` deltaP `-6.6922` edge `3.1172` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `29.7362` n `235` status `ready` deltaP `1.188` edge `2.4971` maxDD `-1.1601`
- `risk_on_high->fx_24h` score `6.1447` n `54` status `ready` deltaP `61.8055` edge `0.1133` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.1447` n `54` status `ready` deltaP `61.8055` edge `0.1133` maxDD `-0.0622`
- `news_risk_high->equity_24h` score `5.8114` n `61` status `ready` deltaP `33.5297` edge `0.313` maxDD `-1.5133`
- `news_risk_high->metal_24h` score `3.6352` n `61` status `ready` deltaP `35.4195` edge `0.1079` maxDD `-0.2877`
- `risk_on_high->fx_4h` score `1.3529` n `54` status `ready` deltaP `20.3026` edge `0.0135` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.3529` n `54` status `ready` deltaP `20.3026` edge `0.0135` maxDD `-0.2218`
- `news_risk_high->metal_1h` score `0.8` n `61` status `ready` deltaP `16.9137` edge `0.0134` maxDD `-0.221`
- `news_risk_high->crypto_major_1h` score `0.2918` n `61` status `ready` deltaP `5.588` edge `0.0952` maxDD `-5.2699`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

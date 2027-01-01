# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-01T08:22:33.948172+00:00`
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

- `risk_on_high->unknown_24h` score `512.5204` n `54` status `ready` deltaP `0.6944` edge `42.7054` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `512.5204` n `54` status `ready` deltaP `0.6944` edge `42.7054` maxDD `0.0`
- `news_risk_high->unknown_24h` score `497.6104` n `62` status `ready` deltaP `0.6944` edge `41.4629` maxDD `0.0`
- `market_context_high->unknown_24h` score `379.8712` n `235` status `ready` deltaP `0.6944` edge `31.6513` maxDD `0.0`
- `risk_on_high->unknown_4h` score `172.728` n `54` status `ready` deltaP `5.6402` edge `14.3564` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `172.728` n `54` status `ready` deltaP `5.6402` edge `14.3564` maxDD `0.0`
- `market_context_high->unknown_4h` score `103.346` n `235` status `ready` deltaP `1.3849` edge `8.6202` maxDD `-0.3812`
- `news_risk_high->unknown_4h` score `72.5792` n `62` status `ready` deltaP `2.4144` edge `6.0486` maxDD `-0.6475`
- `news_risk_high->unknown_1h` score `40.4515` n `62` status `ready` deltaP `-10.7543` edge `3.4652` maxDD `-0.8035`
- `risk_on_high->unknown_1h` score `36.571` n `54` status `ready` deltaP `-6.6922` edge `3.1192` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `36.571` n `54` status `ready` deltaP `-6.6922` edge `3.1192` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `29.7602` n `235` status `ready` deltaP `1.188` edge `2.4991` maxDD `-1.1601`
- `risk_on_high->fx_24h` score `6.1459` n `54` status `ready` deltaP `61.8055` edge `0.1134` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.1459` n `54` status `ready` deltaP `61.8055` edge `0.1134` maxDD `-0.0622`
- `news_risk_high->equity_24h` score `5.5303` n `62` status `ready` deltaP `32.2077` edge `0.3048` maxDD `-1.6928`
- `news_risk_high->metal_24h` score `3.6254` n `62` status `ready` deltaP `35.6575` edge `0.1055` maxDD `-0.2877`
- `risk_on_high->fx_4h` score `1.3529` n `54` status `ready` deltaP `20.3026` edge `0.0135` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.3529` n `54` status `ready` deltaP `20.3026` edge `0.0135` maxDD `-0.2218`
- `news_risk_high->metal_1h` score `0.8259` n `62` status `ready` deltaP `17.4425` edge `0.0132` maxDD `-0.221`
- `news_risk_high->crypto_major_1h` score `0.3625` n `62` status `ready` deltaP `6.3019` edge `0.0995` maxDD `-5.2699`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

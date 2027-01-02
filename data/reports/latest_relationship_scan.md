# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T17:37:32.862949+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11550`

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

- `risk_on_high->unknown_24h` score `811.4903` n `54` status `ready` deltaP `3.2986` edge `67.6022` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `811.4903` n `54` status `ready` deltaP `3.2986` edge `67.6022` maxDD `0.0`
- `market_context_high->unknown_24h` score `633.3659` n `236` status `ready` deltaP `3.2986` edge `52.7585` maxDD `0.0`
- `risk_on_high->unknown_4h` score `235.2031` n `54` status `ready` deltaP `3.3537` edge `19.5779` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `235.2031` n `54` status `ready` deltaP `3.3537` edge `19.5779` maxDD `0.0`
- `market_context_high->unknown_4h` score `165.3146` n `236` status `ready` deltaP `-0.0361` edge `13.7933` maxDD `-0.3476`
- `risk_on_high->unknown_1h` score `45.184` n `54` status `ready` deltaP `-10.4347` edge `3.8619` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `45.184` n `54` status `ready` deltaP `-10.4347` edge `3.8619` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `36.8996` n `236` status `ready` deltaP `-2.5094` edge `3.1187` maxDD `-1.1601`
- `news_risk_high->unknown_1h` score `21.5841` n `56` status `ready` deltaP `6.2981` edge `1.7618` maxDD `-0.0755`
- `risk_on_high->fx_24h` score `6.6183` n `54` status `ready` deltaP `66.8402` edge `0.1192` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.6183` n `54` status `ready` deltaP `66.8402` edge `0.1192` maxDD `-0.0622`
- `news_risk_high->crypto_alt_4h` score `1.8547` n `44` status `ready` deltaP `10.3104` edge `0.3` maxDD `-6.143`
- `risk_on_high->fx_4h` score `1.6904` n `54` status `ready` deltaP `24.266` edge `0.0152` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.6904` n `54` status `ready` deltaP `24.266` edge `0.0152` maxDD `-0.2218`
- `news_risk_high->commodity_4h` score `1.3141` n `44` status `ready` deltaP `4.8504` edge `0.1674` maxDD `-2.5514`
- `news_risk_high->crypto_alt_1h` score `0.4578` n `56` status `ready` deltaP `3.8708` edge `0.1135` maxDD `-3.782`
- `news_risk_high->crypto_major_1h` score `0.2867` n `56` status `ready` deltaP `6.5547` edge `0.0957` maxDD `-5.8783`
- `risk_on_high->fx_1h` score `0.1148` n `54` status `ready` deltaP `8.7935` edge `0.0035` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `0.1148` n `54` status `ready` deltaP `8.7935` edge `0.0035` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

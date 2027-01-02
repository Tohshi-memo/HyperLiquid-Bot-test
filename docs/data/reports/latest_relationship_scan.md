# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T15:52:28.925884+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11522`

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

- `risk_on_high->unknown_24h` score `796.1051` n `54` status `ready` deltaP `3.2986` edge `66.3201` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `796.1051` n `54` status `ready` deltaP `3.2986` edge `66.3201` maxDD `0.0`
- `market_context_high->unknown_24h` score `629.6519` n `241` status `ready` deltaP `3.2986` edge `52.449` maxDD `0.0`
- `risk_on_high->unknown_4h` score `235.5297` n `54` status `ready` deltaP `3.5061` edge `19.6041` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `235.5297` n `54` status `ready` deltaP `3.5061` edge `19.6041` maxDD `0.0`
- `market_context_high->unknown_4h` score `156.28` n `241` status `ready` deltaP `-0.2283` edge `13.0417` maxDD `-0.3476`
- `risk_on_high->unknown_1h` score `47.3728` n `54` status `ready` deltaP `-10.1353` edge `4.0423` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `47.3728` n `54` status `ready` deltaP `-10.1353` edge `4.0423` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `36.9484` n `241` status `ready` deltaP `-1.9902` edge `3.1193` maxDD `-1.1601`
- `news_risk_high->unknown_4h` score `29.8485` n `37` status `ready` deltaP `3.5061` edge `2.464` maxDD `0.0`
- `news_risk_high->unknown_1h` score `8.3937` n `49` status `ready` deltaP `6.3424` edge `0.6623` maxDD `-0.0755`
- `risk_on_high->fx_24h` score `6.6159` n `54` status `ready` deltaP `66.8402` edge `0.119` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.6159` n `54` status `ready` deltaP `66.8402` edge `0.119` maxDD `-0.0622`
- `news_risk_high->crypto_alt_4h` score `3.5669` n `37` status `ready` deltaP `18.0249` edge `0.4067` maxDD `-3.2319`
- `news_risk_high->commodity_4h` score `1.7136` n `37` status `ready` deltaP `11.5524` edge `0.2329` maxDD `-2.5514`
- `risk_on_high->fx_4h` score `1.666` n `54` status `ready` deltaP `23.9611` edge `0.0152` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.666` n `54` status `ready` deltaP `23.9611` edge `0.0152` maxDD `-0.2218`
- `news_risk_high->crypto_major_4h` score `1.1757` n `37` status `ready` deltaP `10.2217` edge `0.2017` maxDD `-6.8625`
- `news_risk_high->metal_4h` score `0.2824` n `37` status `ready` deltaP `9.4595` edge `0.0007` maxDD `-0.5375`
- `news_risk_high->crypto_alt_1h` score `0.2736` n `49` status `ready` deltaP `1.9186` edge `0.1029` maxDD `-3.782`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

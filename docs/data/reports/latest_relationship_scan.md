# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T14:07:36.433791+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11234`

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

- `risk_on_high->unknown_24h` score `787.3955` n `54` status `ready` deltaP `3.2986` edge `65.5943` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `787.3955` n `54` status `ready` deltaP `3.2986` edge `65.5943` maxDD `0.0`
- `market_context_high->unknown_24h` score `603.3635` n `245` status `ready` deltaP `3.2986` edge `50.2583` maxDD `0.0`
- `risk_on_high->unknown_4h` score `237.0339` n `54` status `ready` deltaP `3.9634` edge `19.7264` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `237.0339` n `54` status `ready` deltaP `3.9634` edge `19.7264` maxDD `0.0`
- `market_context_high->unknown_4h` score `150.213` n `245` status `ready` deltaP `-0.1182` edge `12.5358` maxDD `-0.3812`
- `news_risk_high->unknown_4h` score `77.2059` n `30` status `ready` deltaP `3.9634` edge `6.4074` maxDD `0.0`
- `risk_on_high->unknown_1h` score `48.2415` n `54` status `ready` deltaP `-9.5365` edge `4.1107` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `48.2415` n `54` status `ready` deltaP `-9.5365` edge `4.1107` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `36.1168` n `245` status `ready` deltaP `-1.6302` edge `3.0476` maxDD `-1.1601`
- `news_risk_high->unknown_1h` score `11.1204` n `42` status `ready` deltaP `6.601` edge `0.8878` maxDD `-0.0755`
- `news_risk_high->crypto_alt_4h` score `9.3054` n `30` status `ready` deltaP `33.7906` edge `0.5826` maxDD `-1.26`
- `news_risk_high->crypto_major_4h` score `6.7473` n `30` status `ready` deltaP `23.4857` edge `0.4317` maxDD `-0.7467`
- `risk_on_high->fx_24h` score `6.6123` n `54` status `ready` deltaP `66.8402` edge `0.1187` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.6123` n `54` status `ready` deltaP `66.8402` edge `0.1187` maxDD `-0.0622`
- `news_risk_high->crypto_alt_1h` score `2.0212` n `42` status `ready` deltaP `7.8914` edge `0.1741` maxDD `-1.9957`
- `risk_on_high->fx_4h` score `1.5771` n `54` status `ready` deltaP `22.8941` edge `0.0149` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.5771` n `54` status `ready` deltaP `22.8941` edge `0.0149` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `1.3976` n `30` status `ready` deltaP `19.8476` edge `0.0117` maxDD `-0.5375`
- `news_risk_high->crypto_major_1h` score `1.3708` n `42` status `ready` deltaP `10.8711` edge `0.1587` maxDD `-2.101`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-01T10:22:29.195540+00:00`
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

- `news_risk_high->unknown_24h` score `560.4533` n `55` status `ready` deltaP `1.0417` edge `46.6975` maxDD `0.0`
- `risk_on_high->unknown_24h` score `524.8529` n `54` status `ready` deltaP `1.0417` edge `43.7308` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `524.8529` n `54` status `ready` deltaP `1.0417` edge `43.7308` maxDD `0.0`
- `market_context_high->unknown_24h` score `392.2037` n `235` status `ready` deltaP `1.0417` edge `32.6767` maxDD `0.0`
- `risk_on_high->unknown_4h` score `168.7884` n `54` status `ready` deltaP `5.6402` edge `14.0281` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `168.7884` n `54` status `ready` deltaP `5.6402` edge `14.0281` maxDD `0.0`
- `news_risk_high->unknown_4h` score `123.9168` n `55` status `ready` deltaP `5.6402` edge `10.2888` maxDD `0.0`
- `market_context_high->unknown_4h` score `99.4064` n `235` status `ready` deltaP `1.3849` edge `8.2919` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `59.0916` n `55` status `ready` deltaP `-6.8046` edge `4.9912` maxDD `-0.7229`
- `risk_on_high->unknown_1h` score `36.0239` n `54` status `ready` deltaP `-7.1413` edge `3.0766` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `36.0239` n `54` status `ready` deltaP `-7.1413` edge `3.0766` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `29.2131` n `235` status `ready` deltaP `0.7389` edge `2.4565` maxDD `-1.1601`
- `news_risk_high->equity_24h` score `7.7069` n `55` status `ready` deltaP `42.4716` edge `0.3714` maxDD `-0.3174`
- `risk_on_high->fx_24h` score `6.1833` n `54` status `ready` deltaP `62.1527` edge `0.1142` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.1833` n `54` status `ready` deltaP `62.1527` edge `0.1142` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.7116` n `55` status `ready` deltaP `33.81` edge `0.125` maxDD `-0.2877`
- `news_risk_high->crypto_major_24h` score `1.6901` n `55` status `ready` deltaP `15.2999` edge `0.6034` maxDD `-31.4306`
- `risk_on_high->fx_4h` score `1.3493` n `54` status `ready` deltaP `20.3026` edge `0.0132` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.3493` n `54` status `ready` deltaP `20.3026` edge `0.0132` maxDD `-0.2218`
- `news_risk_high->metal_1h` score `0.8319` n `55` status `ready` deltaP `17.2727` edge `0.0151` maxDD `-0.221`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

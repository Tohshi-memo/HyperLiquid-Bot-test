# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-29T06:52:35.278250+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12517`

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

- `market_context_high->unknown_24h` score `472.2271` n `199` status `ready` deltaP `0.8636` edge `39.3465` maxDD `0.0`
- `news_risk_high->unknown_24h` score `430.8043` n `74` status `ready` deltaP `0.8636` edge `35.8946` maxDD `0.0`
- `risk_on_high->unknown_24h` score `339.8095` n `58` status `ready` deltaP `0.8636` edge `28.3117` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `339.8095` n `58` status `ready` deltaP `0.8636` edge `28.3117` maxDD `0.0`
- `market_context_high->unknown_4h` score `132.9836` n `233` status `ready` deltaP `6.7644` edge `11.0458` maxDD `-0.3812`
- `risk_on_high->unknown_4h` score `98.5174` n `58` status `ready` deltaP `10.1979` edge `8.1418` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `98.5174` n `58` status `ready` deltaP `10.1979` edge `8.1418` maxDD `0.0`
- `news_risk_high->unknown_1h` score `9.8777` n `74` status `ready` deltaP `-5.903` edge `0.8901` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `3.1028` n `58` status `ready` deltaP `34.9085` edge `0.047` maxDD `-0.3591`
- `risk_on_and_context->fx_24h` score `3.1028` n `58` status `ready` deltaP `34.9085` edge `0.047` maxDD `-0.3591`
- `news_risk_high->commodity_24h` score `1.8568` n `74` status `ready` deltaP `24.651` edge `0.302` maxDD `-3.596`
- `news_risk_high->fx_4h` score `0.8195` n `74` status `ready` deltaP `18.4232` edge `0.0034` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6461` n `74` status `ready` deltaP `11.709` edge `0.0016` maxDD `-0.0655`
- `news_risk_high->metal_4h` score `0.4618` n `74` status `ready` deltaP `13.8611` edge `-0.0107` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.4359` n `74` status `ready` deltaP `18.7532` edge `-0.0476` maxDD `-0.2877`
- `market_context_high->fx_24h` score `0.3674` n `199` status `ready` deltaP `16.8267` edge `0.0232` maxDD `-1.0474`
- `risk_on_high->fx_4h` score `0.2577` n `58` status `ready` deltaP `12.5518` edge `0.0028` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.2577` n `58` status `ready` deltaP `12.5518` edge `0.0028` maxDD `-0.2748`
- `news_risk_high->metal_1h` score `0.0153` n `74` status `ready` deltaP `4.5234` edge `-0.0046` maxDD `-0.221`
- `risk_on_high->fx_1h` score `-0.132` n `58` status `ready` deltaP `4.3465` edge `0.0015` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

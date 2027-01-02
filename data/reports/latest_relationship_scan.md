# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T03:07:32.761020+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11047`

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

- `news_risk_high->unknown_24h` score `841.1485` n `34` status `ready` deltaP `3.6458` edge `70.0714` maxDD `0.0`
- `risk_on_high->unknown_24h` score `681.1189` n `54` status `ready` deltaP `3.6458` edge `56.7356` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `681.1189` n `54` status `ready` deltaP `3.6458` edge `56.7356` maxDD `0.0`
- `market_context_high->unknown_24h` score `548.4697` n `235` status `ready` deltaP `3.6458` edge `45.6815` maxDD `0.0`
- `risk_on_high->unknown_4h` score `230.6472` n `54` status `ready` deltaP `5.6402` edge `19.183` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `230.6472` n `54` status `ready` deltaP `5.6402` edge `19.183` maxDD `0.0`
- `news_risk_high->unknown_4h` score `149.9964` n `41` status `ready` deltaP `5.6402` edge `12.4621` maxDD `0.0`
- `market_context_high->unknown_4h` score `143.8263` n `245` status `ready` deltaP `1.5586` edge `11.9924` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `77.7768` n `41` status `ready` deltaP `-6.4445` edge `6.5459` maxDD `-0.7229`
- `risk_on_high->unknown_1h` score `46.0728` n `54` status `ready` deltaP `-7.8898` edge `3.919` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `46.0728` n `54` status `ready` deltaP `-7.8898` edge `3.919` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `33.9481` n `245` status `ready` deltaP `0.0165` edge `2.8559` maxDD `-1.1601`
- `news_risk_high->crypto_major_24h` score `22.8069` n `34` status `ready` deltaP `48.1107` edge `1.6272` maxDD `-3.1222`
- `news_risk_high->equity_24h` score `9.9111` n `34` status `ready` deltaP `48.6315` edge `0.5116` maxDD `-0.1239`
- `news_risk_high->crypto_alt_24h` score `8.3525` n `34` status `ready` deltaP `17.2896` edge `1.0658` maxDD `-5.4847`
- `news_risk_high->metal_24h` score `7.4218` n `34` status `ready` deltaP `53.4722` edge `0.262` maxDD `0.0`
- `risk_on_high->fx_24h` score `6.5356` n `54` status `ready` deltaP `65.9722` edge `0.1181` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.5356` n `54` status `ready` deltaP `65.9722` edge `0.1181` maxDD `-0.0622`
- `news_risk_high->crypto_major_4h` score `6.1779` n `41` status `ready` deltaP `28.2012` edge `0.3807` maxDD `-2.977`
- `news_risk_high->crypto_alt_4h` score `2.9112` n `41` status `ready` deltaP `13.8719` edge `0.3665` maxDD `-4.1931`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

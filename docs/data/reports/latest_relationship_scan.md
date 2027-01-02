# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T05:07:29.548268+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11046`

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

- `news_risk_high->unknown_24h` score `875.9226` n `32` status `ready` deltaP `3.4722` edge `72.9704` maxDD `0.0`
- `risk_on_high->unknown_24h` score `693.543` n `54` status `ready` deltaP `3.4722` edge `57.7721` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `693.543` n `54` status `ready` deltaP `3.4722` edge `57.7721` maxDD `0.0`
- `market_context_high->unknown_24h` score `560.8938` n `235` status `ready` deltaP `3.4722` edge `46.718` maxDD `0.0`
- `risk_on_high->unknown_4h` score `229.042` n `54` status `ready` deltaP `5.0305` edge `19.0533` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `229.042` n `54` status `ready` deltaP `5.0305` edge `19.0533` maxDD `0.0`
- `news_risk_high->unknown_4h` score `169.5592` n `39` status `ready` deltaP `5.0305` edge `14.0964` maxDD `0.0`
- `market_context_high->unknown_4h` score `142.2211` n `245` status `ready` deltaP `0.9489` edge `11.8627` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `83.7092` n `39` status `ready` deltaP `-7.4697` edge `7.0471` maxDD `-0.7229`
- `risk_on_high->unknown_1h` score `46.308` n `54` status `ready` deltaP `-8.0395` edge `3.9396` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `46.308` n `54` status `ready` deltaP `-8.0395` edge `3.9396` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `34.1833` n `245` status `ready` deltaP `-0.1332` edge `2.8765` maxDD `-1.1601`
- `news_risk_high->crypto_major_24h` score `26.4577` n `32` status `ready` deltaP `54.1667` edge `1.8437` maxDD `0.0`
- `news_risk_high->crypto_alt_24h` score `16.283` n `32` status `ready` deltaP `21.7014` edge `1.27` maxDD `-1.9541`
- `news_risk_high->equity_24h` score `10.384` n `32` status `ready` deltaP `49.6528` edge `0.5442` maxDD `-0.1239`
- `news_risk_high->crypto_major_4h` score `7.8371` n `39` status `ready` deltaP `32.0239` edge `0.4656` maxDD `-0.7467`
- `news_risk_high->metal_24h` score `7.8173` n `32` status `ready` deltaP `54.8611` edge `0.2857` maxDD `0.0`
- `risk_on_high->fx_24h` score `6.5356` n `54` status `ready` deltaP `65.9722` edge `0.1181` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.5356` n `54` status `ready` deltaP `65.9722` edge `0.1181` maxDD `-0.0622`
- `news_risk_high->crypto_alt_4h` score `3.6658` n `39` status `ready` deltaP `17.124` edge `0.4183` maxDD `-2.9991`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

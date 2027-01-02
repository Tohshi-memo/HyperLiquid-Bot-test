# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T04:07:28.839441+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11058`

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

- `news_risk_high->unknown_24h` score `871.8553` n `32` status `ready` deltaP `3.6458` edge `72.6303` maxDD `0.0`
- `risk_on_high->unknown_24h` score `689.4757` n `54` status `ready` deltaP `3.6458` edge `57.432` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `689.4757` n `54` status `ready` deltaP `3.6458` edge `57.432` maxDD `0.0`
- `market_context_high->unknown_24h` score `556.8265` n `235` status `ready` deltaP `3.6458` edge `46.3779` maxDD `0.0`
- `risk_on_high->unknown_4h` score `229.6856` n `54` status `ready` deltaP `5.3354` edge `19.1049` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `229.6856` n `54` status `ready` deltaP `5.3354` edge `19.1049` maxDD `0.0`
- `news_risk_high->unknown_4h` score `170.2028` n `39` status `ready` deltaP `5.3354` edge `14.148` maxDD `0.0`
- `market_context_high->unknown_4h` score `142.8647` n `245` status `ready` deltaP `1.2538` edge `11.9143` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `83.6084` n `39` status `ready` deltaP `-7.4697` edge `7.0387` maxDD `-0.7229`
- `risk_on_high->unknown_1h` score `46.2072` n `54` status `ready` deltaP `-8.0395` edge `3.9312` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `46.2072` n `54` status `ready` deltaP `-8.0395` edge `3.9312` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `34.0825` n `245` status `ready` deltaP `-0.1332` edge `2.8681` maxDD `-1.1601`
- `news_risk_high->crypto_major_24h` score `26.199` n `32` status `ready` deltaP `53.9931` edge `1.8233` maxDD `0.0`
- `news_risk_high->crypto_alt_24h` score `16.0694` n `32` status `ready` deltaP `21.7014` edge `1.2522` maxDD `-1.9541`
- `news_risk_high->equity_24h` score `10.1581` n `32` status `ready` deltaP `48.9583` edge `0.53` maxDD `-0.1239`
- `news_risk_high->crypto_major_4h` score `7.8891` n `39` status `ready` deltaP `32.3288` edge `0.4679` maxDD `-0.7467`
- `news_risk_high->metal_24h` score `7.7437` n `32` status `ready` deltaP `54.1667` edge `0.2842` maxDD `0.0`
- `risk_on_high->fx_24h` score `6.5368` n `54` status `ready` deltaP `65.9722` edge `0.1182` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.5368` n `54` status `ready` deltaP `65.9722` edge `0.1182` maxDD `-0.0622`
- `news_risk_high->crypto_alt_4h` score `3.6588` n `39` status `ready` deltaP `17.124` edge `0.4174` maxDD `-2.9991`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

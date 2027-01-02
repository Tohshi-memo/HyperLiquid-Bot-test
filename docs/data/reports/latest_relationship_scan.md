# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-02T03:37:25.824129+00:00`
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

- `news_risk_high->unknown_24h` score `867.6817` n `32` status `ready` deltaP `3.6458` edge `72.2825` maxDD `0.0`
- `risk_on_high->unknown_24h` score `685.3021` n `54` status `ready` deltaP `3.6458` edge `57.0842` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `685.3021` n `54` status `ready` deltaP `3.6458` edge `57.0842` maxDD `0.0`
- `market_context_high->unknown_24h` score `552.6529` n `235` status `ready` deltaP `3.6458` edge `46.0301` maxDD `0.0`
- `risk_on_high->unknown_4h` score `230.5248` n `54` status `ready` deltaP `5.6402` edge `19.1728` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `230.5248` n `54` status `ready` deltaP `5.6402` edge `19.1728` maxDD `0.0`
- `news_risk_high->unknown_4h` score `171.042` n `39` status `ready` deltaP `5.6402` edge `14.2159` maxDD `0.0`
- `market_context_high->unknown_4h` score `143.7039` n `245` status `ready` deltaP `1.5586` edge `11.9822` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `83.6264` n `39` status `ready` deltaP `-7.32` edge `7.0392` maxDD `-0.7229`
- `risk_on_high->unknown_1h` score `46.2252` n `54` status `ready` deltaP `-7.8898` edge `3.9317` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `46.2252` n `54` status `ready` deltaP `-7.8898` edge `3.9317` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `34.1005` n `245` status `ready` deltaP `0.0165` edge `2.8686` maxDD `-1.1601`
- `news_risk_high->crypto_major_24h` score `26.1054` n `32` status `ready` deltaP `53.9931` edge `1.8155` maxDD `0.0`
- `news_risk_high->crypto_alt_24h` score `15.977` n `32` status `ready` deltaP `21.7014` edge `1.2445` maxDD `-1.9541`
- `news_risk_high->equity_24h` score `10.0571` n `32` status `ready` deltaP `48.6111` edge `0.5239` maxDD `-0.1239`
- `news_risk_high->crypto_major_4h` score `7.9011` n `39` status `ready` deltaP `32.3288` edge `0.4689` maxDD `-0.7467`
- `news_risk_high->metal_24h` score `7.7064` n `32` status `ready` deltaP `53.8194` edge `0.2834` maxDD `0.0`
- `risk_on_high->fx_24h` score `6.5368` n `54` status `ready` deltaP `65.9722` edge `0.1182` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.5368` n `54` status `ready` deltaP `65.9722` edge `0.1182` maxDD `-0.0622`
- `news_risk_high->crypto_alt_4h` score `3.6346` n `39` status `ready` deltaP `17.124` edge `0.4143` maxDD `-2.9991`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

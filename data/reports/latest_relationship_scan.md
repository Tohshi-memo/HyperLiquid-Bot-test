# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-30T22:37:27.772328+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12967`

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

- `risk_on_high->unknown_24h` score `418.6078` n `54` status `ready` deltaP `0.8681` edge `34.8782` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `418.6078` n `54` status `ready` deltaP `0.8681` edge `34.8782` maxDD `0.0`
- `news_risk_high->unknown_24h` score `412.7002` n `74` status `ready` deltaP `0.8681` edge `34.3859` maxDD `0.0`
- `market_context_high->unknown_24h` score `308.9194` n `231` status `ready` deltaP `0.8681` edge `25.7375` maxDD `0.0`
- `risk_on_high->unknown_4h` score `111.451` n `54` status `ready` deltaP `7.3171` edge `9.2388` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `111.451` n `54` status `ready` deltaP `7.3171` edge `9.2388` maxDD `0.0`
- `market_context_high->unknown_4h` score `57.4074` n `241` status `ready` deltaP `3.1677` edge `4.7801` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `33.2388` n `83` status `ready` deltaP `-5.6543` edge `2.8352` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `4.8852` n `54` status `ready` deltaP `49.8263` edge `0.0882` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `4.8852` n `54` status `ready` deltaP `49.8263` edge `0.0882` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.9775` n `74` status `ready` deltaP `37.8378` edge `0.1203` maxDD `-0.2877`
- `news_risk_high->commodity_24h` score `1.8531` n `74` status `ready` deltaP `25.0891` edge `0.2986` maxDD `-3.596`
- `news_risk_high->equity_24h` score `1.7991` n `74` status `ready` deltaP `14.3581` edge `0.365` maxDD `-8.4057`
- `risk_on_high->fx_4h` score `0.9721` n `54` status `ready` deltaP `16.1868` edge `0.0092` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `0.9721` n `54` status `ready` deltaP `16.1868` edge `0.0092` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `0.9696` n `83` status `ready` deltaP `15.8573` edge `0.0193` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.6274` n `83` status `ready` deltaP `13.2638` edge `0.0156` maxDD `-0.221`
- `news_risk_high->fx_1h` score `0.2003` n `83` status `ready` deltaP `7.9738` edge `0.0001` maxDD `-0.2065`
- `news_risk_high->crypto_alt_4h` score `0.1316` n `83` status `ready` deltaP `12.7736` edge `0.1636` maxDD `-13.0232`
- `news_risk_high->crypto_alt_1h` score `0.1201` n `83` status `ready` deltaP `3.3259` edge `0.0864` maxDD `-3.8849`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

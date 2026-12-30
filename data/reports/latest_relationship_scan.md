# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-30T22:52:31.561259+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12887`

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

- `risk_on_high->unknown_24h` score `419.035` n `54` status `ready` deltaP `0.8681` edge `34.9138` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `419.035` n `54` status `ready` deltaP `0.8681` edge `34.9138` maxDD `0.0`
- `news_risk_high->unknown_24h` score `413.1274` n `74` status `ready` deltaP `0.8681` edge `34.4215` maxDD `0.0`
- `market_context_high->unknown_24h` score `313.897` n `230` status `ready` deltaP `0.8681` edge `26.1523` maxDD `0.0`
- `risk_on_high->unknown_4h` score `114.853` n `54` status `ready` deltaP `7.3171` edge `9.5223` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `114.853` n `54` status `ready` deltaP `7.3171` edge `9.5223` maxDD `0.0`
- `market_context_high->unknown_4h` score `53.4713` n `240` status `ready` deltaP `3.1504` edge `4.4522` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `33.2016` n `83` status `ready` deltaP `-5.6543` edge `2.8321` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `4.9015` n `54` status `ready` deltaP `50.0` edge `0.0884` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `4.9015` n `54` status `ready` deltaP `50.0` edge `0.0884` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `4.0022` n `74` status `ready` deltaP `38.0114` edge `0.1212` maxDD `-0.2877`
- `news_risk_high->commodity_24h` score `1.8523` n `74` status `ready` deltaP `25.0891` edge `0.2985` maxDD `-3.596`
- `news_risk_high->equity_24h` score `1.8175` n `74` status `ready` deltaP `14.5317` edge `0.3662` maxDD `-8.4057`
- `risk_on_high->fx_4h` score `0.9587` n `54` status `ready` deltaP `16.0343` edge `0.0091` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `0.9587` n `54` status `ready` deltaP `16.0343` edge `0.0091` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `0.9562` n `83` status `ready` deltaP `15.7049` edge `0.0192` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.6274` n `83` status `ready` deltaP `13.2638` edge `0.0156` maxDD `-0.221`
- `news_risk_high->fx_1h` score `0.1925` n `83` status `ready` deltaP `7.8241` edge `0.0001` maxDD `-0.2065`
- `news_risk_high->crypto_alt_4h` score `0.1196` n `83` status `ready` deltaP `12.7736` edge `0.1626` maxDD `-13.0232`
- `news_risk_high->crypto_alt_1h` score `0.1153` n `83` status `ready` deltaP `3.3259` edge `0.086` maxDD `-3.8849`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

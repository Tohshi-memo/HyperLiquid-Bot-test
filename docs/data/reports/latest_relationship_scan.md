# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-30T23:07:39.959334+00:00`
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

- `risk_on_high->unknown_24h` score `419.4622` n `54` status `ready` deltaP `0.8681` edge `34.9494` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `419.4622` n `54` status `ready` deltaP `0.8681` edge `34.9494` maxDD `0.0`
- `news_risk_high->unknown_24h` score `413.5546` n `74` status `ready` deltaP `0.8681` edge `34.4571` maxDD `0.0`
- `market_context_high->unknown_24h` score `318.9118` n `229` status `ready` deltaP `0.8681` edge `26.5702` maxDD `0.0`
- `risk_on_high->unknown_4h` score `118.1638` n `54` status `ready` deltaP `7.3171` edge `9.7982` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `118.1638` n `54` status `ready` deltaP `7.3171` edge `9.7982` maxDD `0.0`
- `market_context_high->unknown_4h` score `49.3995` n `239` status `ready` deltaP `3.133` edge `4.113` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `33.0864` n `83` status `ready` deltaP `-5.6543` edge `2.8225` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `4.9178` n `54` status `ready` deltaP `50.1736` edge `0.0886` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `4.9178` n `54` status `ready` deltaP `50.1736` edge `0.0886` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `4.0256` n `74` status `ready` deltaP `38.185` edge `0.122` maxDD `-0.2877`
- `news_risk_high->commodity_24h` score `1.8508` n `74` status `ready` deltaP `25.0891` edge `0.2983` maxDD `-3.596`
- `news_risk_high->equity_24h` score `1.839` n `74` status `ready` deltaP `14.7053` edge `0.3678` maxDD `-8.4057`
- `risk_on_high->fx_4h` score `0.9709` n `54` status `ready` deltaP `16.1868` edge `0.0091` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `0.9709` n `54` status `ready` deltaP `16.1868` edge `0.0091` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `0.9574` n `83` status `ready` deltaP `15.7049` edge `0.0193` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.6274` n `83` status `ready` deltaP `13.2638` edge `0.0156` maxDD `-0.221`
- `news_risk_high->fx_1h` score `0.1925` n `83` status `ready` deltaP `7.8241` edge `0.0001` maxDD `-0.2065`
- `news_risk_high->crypto_alt_1h` score `0.1117` n `83` status `ready` deltaP `3.3259` edge `0.0857` maxDD `-3.8849`
- `news_risk_high->crypto_alt_4h` score `0.1016` n `83` status `ready` deltaP `12.7736` edge `0.1611` maxDD `-13.0232`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

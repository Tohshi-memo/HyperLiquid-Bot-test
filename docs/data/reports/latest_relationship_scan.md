# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-31T00:07:34.493254+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12727`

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

- `risk_on_high->unknown_24h` score `420.6466` n `54` status `ready` deltaP `0.8681` edge `35.0481` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `420.6466` n `54` status `ready` deltaP `0.8681` edge `35.0481` maxDD `0.0`
- `news_risk_high->unknown_24h` score `414.739` n `74` status `ready` deltaP `0.8681` edge `34.5558` maxDD `0.0`
- `market_context_high->unknown_24h` score `320.0962` n `229` status `ready` deltaP `0.8681` edge `26.6689` maxDD `0.0`
- `risk_on_high->unknown_4h` score `124.6794` n `54` status `ready` deltaP `7.0122` edge `10.3432` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `124.6794` n `54` status `ready` deltaP `7.0122` edge `10.3432` maxDD `0.0`
- `market_context_high->unknown_4h` score `55.9151` n `239` status `ready` deltaP `2.8281` edge `4.658` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `35.13` n `83` status `ready` deltaP `-5.5046` edge `2.9918` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `4.9865` n `54` status `ready` deltaP `50.868` edge `0.0897` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `4.9865` n `54` status `ready` deltaP `50.868` edge `0.0897` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `4.122` n `74` status `ready` deltaP `38.8795` edge `0.1254` maxDD `-0.2877`
- `news_risk_high->equity_24h` score `1.9273` n `74` status `ready` deltaP `15.3998` edge `0.3745` maxDD `-8.4057`
- `news_risk_high->commodity_24h` score `1.8484` n `74` status `ready` deltaP `25.0891` edge `0.298` maxDD `-3.596`
- `risk_on_high->fx_4h` score `1.0233` n `54` status `ready` deltaP `16.7965` edge `0.0094` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.0233` n `54` status `ready` deltaP `16.7965` edge `0.0094` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `0.9744` n `83` status `ready` deltaP `15.8573` edge `0.0197` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.6367` n `83` status `ready` deltaP `13.4135` edge `0.0158` maxDD `-0.221`
- `news_risk_high->fx_1h` score `0.2088` n `83` status `ready` deltaP `8.1235` edge `0.0002` maxDD `-0.2065`
- `news_risk_high->crypto_alt_1h` score `0.0734` n `83` status `ready` deltaP `3.0265` edge `0.0845` maxDD `-3.8849`
- `news_risk_high->fx_4h` score `0.0639` n `83` status `ready` deltaP `11.0178` edge `-0.0023` maxDD `-0.7036`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

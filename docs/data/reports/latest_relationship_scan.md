# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-30T12:37:36.151261+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `13143`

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

- `risk_on_high->unknown_24h` score `398.6374` n `54` status `ready` deltaP `0.8681` edge `33.214` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `398.6374` n `54` status `ready` deltaP `0.8681` edge `33.214` maxDD `0.0`
- `news_risk_high->unknown_24h` score `392.7298` n `74` status `ready` deltaP `0.8681` edge `32.7217` maxDD `0.0`
- `market_context_high->unknown_24h` score `376.7662` n `221` status `ready` deltaP `0.8681` edge `31.3914` maxDD `0.0`
- `risk_on_high->unknown_4h` score `93.8436` n `54` status `ready` deltaP `7.4695` edge `7.7705` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `93.8436` n `54` status `ready` deltaP `7.4695` edge `7.7705` maxDD `0.0`
- `market_context_high->unknown_4h` score `57.4783` n `254` status `ready` deltaP `3.1388` edge `4.7862` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `34.5539` n `83` status `ready` deltaP `-4.9058` edge `2.9398` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `4.188` n `54` status `ready` deltaP `42.8819` edge `0.0764` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `4.188` n `54` status `ready` deltaP `42.8819` edge `0.0764` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `2.7019` n `74` status `ready` deltaP `30.8934` edge `0.0603` maxDD `-0.2877`
- `news_risk_high->commodity_24h` score `1.7033` n `74` status `ready` deltaP `25.0891` edge `0.2794` maxDD `-3.596`
- `risk_on_high->fx_4h` score `1.1646` n `54` status `ready` deltaP `18.4733` edge `0.01` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.1646` n `54` status `ready` deltaP `18.4733` edge `0.01` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `0.7072` n `83` status `ready` deltaP `14.3329` edge `0.0076` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.5674` n `83` status `ready` deltaP `12.3656` edge `0.0139` maxDD `-0.221`
- `news_risk_high->fx_1h` score `0.226` n `83` status `ready` deltaP `8.4229` edge `0.0004` maxDD `-0.2065`
- `news_risk_high->fx_4h` score `0.1558` n `83` status `ready` deltaP `12.6946` edge `-0.0017` maxDD `-0.7036`
- `news_risk_high->equity_24h` score `-0.0565` n `74` status `ready` deltaP `7.4137` edge `0.1734` maxDD `-8.4057`
- `news_risk_high->crypto_alt_1h` score `-0.0609` n `83` status `ready` deltaP `2.1283` edge `0.0793` maxDD `-3.8849`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

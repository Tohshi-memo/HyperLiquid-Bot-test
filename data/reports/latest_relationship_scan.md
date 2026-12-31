# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-31T08:52:43.797602+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12525`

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

- `news_risk_high->unknown_24h` score `402.547` n `83` status `ready` deltaP `0.8681` edge `33.5398` maxDD `0.0`
- `risk_on_high->unknown_24h` score `401.8234` n `54` status `ready` deltaP `0.8681` edge `33.4795` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `401.8234` n `54` status `ready` deltaP `0.8681` edge `33.4795` maxDD `0.0`
- `market_context_high->unknown_24h` score `324.7918` n `225` status `ready` deltaP `0.8681` edge `27.0602` maxDD `0.0`
- `risk_on_high->unknown_4h` score `144.3682` n `54` status `ready` deltaP `6.4024` edge `11.988` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `144.3682` n `54` status `ready` deltaP `6.4024` edge `11.988` maxDD `0.0`
- `market_context_high->unknown_4h` score `74.5182` n `235` status `ready` deltaP `2.1471` edge `6.2128` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `37.7005` n `83` status `ready` deltaP `-6.1034` edge `3.21` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `5.6274` n `54` status `ready` deltaP `56.9444` edge `0.1026` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `5.6274` n `54` status `ready` deltaP `56.9444` edge `0.1026` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `5.3276` n `83` status `ready` deltaP `40.7191` edge `0.2136` maxDD `-0.2877`
- `risk_on_high->unknown_1h` score `2.0396` n `54` status `ready` deltaP `-5.3448` edge `0.2326` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `2.0396` n `54` status `ready` deltaP `-5.3448` edge `0.2326` maxDD `-1.1601`
- `news_risk_high->commodity_24h` score `1.8286` n `83` status `ready` deltaP `27.5436` edge `0.2791` maxDD `-3.596`
- `risk_on_high->fx_4h` score `1.3201` n `54` status `ready` deltaP `19.9977` edge `0.0128` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.3201` n `54` status `ready` deltaP `19.9977` edge `0.0128` maxDD `-0.2218`
- `news_risk_high->equity_24h` score `0.9615` n `83` status `ready` deltaP `14.7653` edge `0.2549` maxDD `-8.4057`
- `news_risk_high->metal_4h` score `0.7627` n `83` status `ready` deltaP `16.4671` edge `-0.002` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.6545` n `83` status `ready` deltaP `14.4614` edge `0.0111` maxDD `-0.221`
- `news_risk_high->fx_1h` score `0.3248` n `83` status `ready` deltaP `10.2193` edge `0.0011` maxDD `-0.2065`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-31T12:52:46.418677+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12510`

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

- `news_risk_high->unknown_24h` score `412.247` n `83` status `ready` deltaP `0.3472` edge `34.3516` maxDD `0.0`
- `risk_on_high->unknown_24h` score `411.5234` n `54` status `ready` deltaP `0.3472` edge `34.2913` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `411.5234` n `54` status `ready` deltaP `0.3472` edge `34.2913` maxDD `0.0`
- `market_context_high->unknown_24h` score `334.4918` n `225` status `ready` deltaP `0.3472` edge `27.872` maxDD `0.0`
- `risk_on_high->unknown_4h` score `170.3038` n `54` status `ready` deltaP `6.4024` edge `14.1493` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `170.3038` n `54` status `ready` deltaP `6.4024` edge `14.1493` maxDD `0.0`
- `market_context_high->unknown_4h` score `100.4538` n `235` status `ready` deltaP `2.1471` edge `8.3741` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `53.7506` n `83` status `ready` deltaP `-6.7022` edge `4.5515` maxDD `-1.2083`
- `risk_on_high->unknown_1h` score `18.0897` n `54` status `ready` deltaP `-5.9436` edge `1.5741` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `18.0897` n `54` status `ready` deltaP `-5.9436` edge `1.5741` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `11.1625` n `235` status `ready` deltaP `1.9366` edge `0.9443` maxDD `-1.1601`
- `risk_on_high->fx_24h` score `5.8748` n `54` status `ready` deltaP `59.7222` edge `0.1047` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `5.8748` n `54` status `ready` deltaP `59.7222` edge `0.1047` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `4.7513` n `83` status `ready` deltaP `37.9413` edge `0.1841` maxDD `-0.2877`
- `news_risk_high->commodity_24h` score `1.4346` n `83` status `ready` deltaP `24.7658` edge `0.2471` maxDD `-3.596`
- `news_risk_high->equity_24h` score `1.4241` n `83` status `ready` deltaP `17.543` edge `0.2957` maxDD `-8.4057`
- `risk_on_high->fx_4h` score `1.2838` n `54` status `ready` deltaP `19.6928` edge `0.0118` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.2838` n `54` status `ready` deltaP `19.6928` edge `0.0118` maxDD `-0.2218`
- `news_risk_high->unknown_4h` score `1.2551` n `83` status `ready` deltaP `3.9928` edge `0.0944` maxDD `-0.6475`
- `news_risk_high->metal_4h` score `0.7687` n `83` status `ready` deltaP `16.4671` edge `-0.0015` maxDD `-0.5375`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-31T15:52:56.519122+00:00`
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

- `news_risk_high->unknown_24h` score `408.3602` n `83` status `ready` deltaP `0.3472` edge `34.0277` maxDD `0.0`
- `risk_on_high->unknown_24h` score `407.6366` n `54` status `ready` deltaP `0.3472` edge `33.9674` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `407.6366` n `54` status `ready` deltaP `0.3472` edge `33.9674` maxDD `0.0`
- `market_context_high->unknown_24h` score `330.605` n `225` status `ready` deltaP `0.3472` edge `27.5481` maxDD `0.0`
- `risk_on_high->unknown_4h` score `172.0294` n `54` status `ready` deltaP `6.4024` edge `14.2931` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `172.0294` n `54` status `ready` deltaP `6.4024` edge `14.2931` maxDD `0.0`
- `market_context_high->unknown_4h` score `102.1794` n `235` status `ready` deltaP `2.1471` edge `8.5179` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `55.3874` n `83` status `ready` deltaP `-6.7022` edge `4.6879` maxDD `-1.2083`
- `risk_on_high->unknown_1h` score `19.7265` n `54` status `ready` deltaP `-5.9436` edge `1.7105` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `19.7265` n `54` status `ready` deltaP `-5.9436` edge `1.7105` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `12.7993` n `235` status `ready` deltaP `1.9366` edge `1.0807` maxDD `-1.1601`
- `risk_on_high->fx_24h` score `5.9139` n `54` status `ready` deltaP `59.8958` edge `0.1068` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `5.9139` n `54` status `ready` deltaP `59.8958` edge `0.1068` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `4.4513` n `83` status `ready` deltaP `37.9413` edge `0.1591` maxDD `-0.2877`
- `news_risk_high->unknown_4h` score `2.9807` n `83` status `ready` deltaP `3.9928` edge `0.2382` maxDD `-0.6475`
- `news_risk_high->equity_24h` score `1.7827` n `83` status `ready` deltaP `19.2792` edge `0.3301` maxDD `-8.4057`
- `risk_on_high->fx_4h` score `1.4505` n `54` status `ready` deltaP `21.5221` edge `0.0135` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.4505` n `54` status `ready` deltaP `21.5221` edge `0.0135` maxDD `-0.2218`
- `news_risk_high->commodity_24h` score `1.2313` n `83` status `ready` deltaP `23.3769` edge `0.2303` maxDD `-3.596`
- `news_risk_high->metal_4h` score `0.6674` n `83` status `ready` deltaP `16.0098` edge `-0.0069` maxDD `-0.5375`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

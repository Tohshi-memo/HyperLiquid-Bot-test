# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-31T10:37:26.340612+00:00`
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

- `news_risk_high->unknown_24h` score `415.2976` n `83` status `ready` deltaP `0.6944` edge `34.6035` maxDD `0.0`
- `risk_on_high->unknown_24h` score `414.574` n `54` status `ready` deltaP `0.6944` edge `34.5432` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `414.574` n `54` status `ready` deltaP `0.6944` edge `34.5432` maxDD `0.0`
- `market_context_high->unknown_24h` score `337.5424` n `225` status `ready` deltaP `0.6944` edge `28.1239` maxDD `0.0`
- `risk_on_high->unknown_4h` score `163.0546` n `54` status `ready` deltaP `6.4024` edge `13.5452` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `163.0546` n `54` status `ready` deltaP `6.4024` edge `13.5452` maxDD `0.0`
- `market_context_high->unknown_4h` score `93.2046` n `235` status `ready` deltaP `2.1471` edge `7.77` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `53.9821` n `83` status `ready` deltaP `-6.2531` edge `4.5678` maxDD `-1.2083`
- `risk_on_high->unknown_1h` score `18.3212` n `54` status `ready` deltaP `-5.4945` edge `1.5904` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `18.3212` n `54` status `ready` deltaP `-5.4945` edge `1.5904` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `11.394` n `235` status `ready` deltaP `2.3857` edge `0.9606` maxDD `-1.1601`
- `risk_on_high->fx_24h` score `5.7342` n `54` status `ready` deltaP `58.1597` edge `0.1034` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `5.7342` n `54` status `ready` deltaP `58.1597` edge `0.1034` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `5.0767` n `83` status `ready` deltaP `39.5038` edge `0.2008` maxDD `-0.2877`
- `news_risk_high->commodity_24h` score `1.6633` n `83` status `ready` deltaP `26.3283` edge `0.266` maxDD `-3.596`
- `risk_on_high->fx_4h` score `1.2874` n `54` status `ready` deltaP `19.6928` edge `0.0121` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.2874` n `54` status `ready` deltaP `19.6928` edge `0.0121` maxDD `-0.2218`
- `news_risk_high->equity_24h` score `1.1401` n `83` status `ready` deltaP `15.9805` edge `0.2697` maxDD `-8.4057`
- `news_risk_high->metal_4h` score `0.7567` n `83` status `ready` deltaP `16.4671` edge `-0.0025` maxDD `-0.5375`
- `news_risk_high->metal_1h` score `0.6358` n `83` status `ready` deltaP `14.162` edge `0.0107` maxDD `-0.221`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

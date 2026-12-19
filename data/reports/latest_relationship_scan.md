# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-19T20:52:31.148979+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `9221`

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

- `news_risk_high->unknown_4h` score `776.3282` n `46` status `ready` deltaP `8.5698` edge `64.6441` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `226.8057` n `39` status `ready` deltaP `-1.9631` edge `18.9233` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `49.7658` n `46` status `ready` deltaP `8.9625` edge `4.1045` maxDD `-0.7014`
- `market_context_high->unknown_1h` score `12.7235` n `49` status `ready` deltaP `9.7611` edge `1.0144` maxDD `-0.5344`
- `news_risk_high->fx_4h` score `1.2893` n `46` status `ready` deltaP `20.5593` edge `0.005` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `1.1152` n `39` status `ready` deltaP `26.4023` edge `-0.0068` maxDD `-0.4321`
- `news_risk_high->metal_1h` score `0.7196` n `46` status `ready` deltaP `12.4447` edge `0.0027` maxDD `-0.056`
- `news_risk_high->metal_4h` score `0.3711` n `46` status `ready` deltaP `9.0403` edge `0.009` maxDD `-0.0677`
- `market_context_high->commodity_4h` score `0.3565` n `37` status `ready` deltaP `-0.0206` edge `0.0538` maxDD `-0.2499`
- `news_risk_high->commodity_4h` score `0.2727` n `46` status `ready` deltaP `11.6715` edge `-0.0097` maxDD `-0.3182`
- `market_context_high->commodity_1h` score `0.2723` n `49` status `ready` deltaP `6.3944` edge `0.0174` maxDD `-0.3427`
- `market_context_high->fx_4h` score `-0.0639` n `37` status `ready` deltaP `6.1058` edge `-0.002` maxDD `-0.4183`
- `market_context_high->fx_1h` score `-0.4325` n `49` status `ready` deltaP `-0.4216` edge `-0.0062` maxDD `-0.3812`
- `news_risk_high->fx_1h` score `-0.6087` n `46` status `ready` deltaP `-5.9229` edge `0.0001` maxDD `-0.0917`
- `market_context_high->equity_4h` score `-0.7951` n `37` status `ready` deltaP `-12.5495` edge `0.0774` maxDD `-2.32`
- `market_context_high->crypto_alt_1h` score `-0.8228` n `49` status `ready` deltaP `6.9932` edge `-0.0786` maxDD `-3.5473`
- `market_context_high->metal_1h` score `-1.0435` n `49` status `ready` deltaP `-5.7008` edge `-0.0083` maxDD `-0.5858`
- `market_context_high->index_4h` score `-1.1701` n `37` status `ready` deltaP `-13.2705` edge `0.0126` maxDD `-0.2651`
- `market_context_high->index_1h` score `-1.5631` n `49` status `ready` deltaP `-10.8854` edge `-0.0079` maxDD `-0.3165`
- `market_context_high->equity_1h` score `-1.624` n `49` status `ready` deltaP `-2.7771` edge `-0.0589` maxDD `-1.967`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

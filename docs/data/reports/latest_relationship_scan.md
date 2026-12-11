# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-11T18:52:39.158965+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10014`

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

- `market_context_high->unknown_24h` score `464.5223` n `31` status `ready` deltaP `2.0833` edge `38.6963` maxDD `0.0`
- `market_context_high->unknown_4h` score `348.4977` n `33` status `ready` deltaP `1.5429` edge `29.0417` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `64.4774` n `49` status `ready` deltaP `44.9193` edge `5.1853` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `49.9188` n `49` status `ready` deltaP `37.5` edge `3.9099` maxDD `0.0`
- `market_context_high->equity_24h` score `30.0807` n `31` status `ready` deltaP `45.1389` edge `2.2058` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `18.9277` n `33` status `ready` deltaP `46.0735` edge `1.2979` maxDD `-1.5535`
- `news_risk_high->equity_24h` score `16.842` n `49` status `ready` deltaP `39.0165` edge `1.1606` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `13.0898` n `49` status `ready` deltaP `31.7259` edge `0.9328` maxDD `-3.2794`
- `news_risk_high->unknown_1h` score `12.7402` n `49` status `ready` deltaP `1.1181` edge `1.0696` maxDD `-0.5632`
- `market_context_high->crypto_alt_24h` score `11.2172` n `31` status `ready` deltaP `34.2742` edge `0.7133` maxDD `-0.2287`
- `news_risk_high->metal_24h` score `9.3106` n `49` status `ready` deltaP `64.2786` edge `0.3516` maxDD `-0.0059`
- `news_risk_high->crypto_alt_4h` score `9.2267` n `49` status `ready` deltaP `28.0674` edge `0.6614` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `7.3912` n `33` status `ready` deltaP `24.2332` edge `0.5051` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `5.7898` n `49` status `ready` deltaP `33.8861` edge `0.3055` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.4015` n `49` status `ready` deltaP `43.7464` edge `0.1727` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `4.2764` n `49` status `ready` deltaP `45.318` edge `0.0732` maxDD `-0.183`
- `market_context_high->crypto_major_1h` score `3.7556` n `33` status `ready` deltaP `11.8037` edge `0.2645` maxDD `-1.0848`
- `market_context_high->index_24h` score `3.4175` n `31` status `ready` deltaP `26.1032` edge `0.1495` maxDD `-0.432`
- `market_context_high->metal_24h` score `2.8347` n `31` status `ready` deltaP `14.7065` edge `0.1852` maxDD `-1.0949`
- `news_risk_high->fx_4h` score `2.6338` n `49` status `ready` deltaP `32.818` edge `0.0188` maxDD `-0.1146`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

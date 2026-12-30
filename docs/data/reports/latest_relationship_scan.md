# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-30T15:52:32.980639+00:00`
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

- `risk_on_high->unknown_24h` score `404.9086` n `54` status `ready` deltaP `0.8681` edge `33.7366` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `404.9086` n `54` status `ready` deltaP `0.8681` edge `33.7366` maxDD `0.0`
- `news_risk_high->unknown_24h` score `399.001` n `74` status `ready` deltaP `0.8681` edge `33.2443` maxDD `0.0`
- `market_context_high->unknown_24h` score `315.5182` n `232` status `ready` deltaP `0.8681` edge `26.2874` maxDD `0.0`
- `risk_on_high->unknown_4h` score `106.6944` n `54` status `ready` deltaP `7.4695` edge `8.8414` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `106.6944` n `54` status `ready` deltaP `7.4695` edge `8.8414` maxDD `0.0`
- `market_context_high->unknown_4h` score `74.152` n `252` status `ready` deltaP `3.1044` edge `6.1759` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `40.5132` n `83` status `ready` deltaP `-5.5046` edge `3.4404` maxDD `-1.2083`
- `risk_on_high->unknown_1h` score `4.9255` n `54` status `ready` deltaP `-4.746` edge `0.4691` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `4.9255` n `54` status `ready` deltaP `-4.746` edge `0.4691` maxDD `-1.1601`
- `risk_on_high->fx_24h` score `4.425` n `54` status `ready` deltaP `45.1388` edge `0.0811` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `4.425` n `54` status `ready` deltaP `45.1388` edge `0.0811` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.1777` n `74` status `ready` deltaP `33.1503` edge `0.0849` maxDD `-0.2877`
- `news_risk_high->commodity_24h` score `1.7728` n `74` status `ready` deltaP `25.0891` edge `0.2883` maxDD `-3.596`
- `risk_on_high->fx_4h` score `1.0209` n `54` status `ready` deltaP `16.7965` edge `0.0092` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.0209` n `54` status `ready` deltaP `16.7965` edge `0.0092` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `0.7288` n `83` status `ready` deltaP `14.3329` edge `0.0094` maxDD `-0.5375`
- `news_risk_high->equity_24h` score `0.6092` n `74` status `ready` deltaP `9.6706` edge `0.2437` maxDD `-8.4057`
- `news_risk_high->metal_1h` score `0.5113` n `83` status `ready` deltaP `11.6171` edge `0.0117` maxDD `-0.221`
- `news_risk_high->fx_1h` score `0.1528` n `83` status `ready` deltaP `7.0756` edge `0.0` maxDD `-0.2065`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-28T15:37:54.839035+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12380`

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

- `market_context_high->unknown_24h` score `602.7857` n `144` status `ready` deltaP `0.6921` edge `50.2319` maxDD `-0.0166`
- `news_risk_high->unknown_24h` score `563.1521` n `74` status `ready` deltaP `1.3865` edge `46.9201` maxDD `0.0`
- `risk_on_high->unknown_4h` score `99.3317` n `58` status `ready` deltaP `8.8415` edge `8.2187` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `99.3317` n `58` status `ready` deltaP `8.8415` edge `8.2187` maxDD `0.0`
- `market_context_high->unknown_4h` score `95.9701` n `223` status `ready` deltaP `4.8056` edge `7.9744` maxDD `-0.3812`
- `news_risk_high->metal_4h` score `0.927` n `74` status `ready` deltaP `17.5758` edge `0.0033` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.7103` n `74` status `ready` deltaP `22.1532` edge `-0.0474` maxDD `-0.2877`
- `news_risk_high->fx_1h` score `0.6054` n `74` status `ready` deltaP `11.2599` edge `0.0012` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.5058` n `74` status `ready` deltaP `14.9967` edge `0.0001` maxDD `-0.3012`
- `news_risk_high->commodity_24h` score `0.2724` n `74` status `ready` deltaP `14.3707` edge `0.1674` maxDD `-3.596`
- `market_context_high->fx_24h` score `0.1659` n `144` status `ready` deltaP `14.1573` edge `0.0242` maxDD `-1.0474`
- `news_risk_high->metal_1h` score `0.1204` n `74` status `ready` deltaP `6.0204` edge `-0.0011` maxDD `-0.221`
- `risk_on_high->fx_4h` score `0.0538` n `58` status `ready` deltaP `9.1253` edge `-0.0005` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.0538` n `58` status `ready` deltaP `9.1253` edge `-0.0005` maxDD `-0.2748`
- `risk_on_high->fx_1h` score `-0.1585` n `58` status `ready` deltaP `3.8974` edge `0.0011` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.1585` n `58` status `ready` deltaP `3.8974` edge `0.0011` maxDD `-0.1253`
- `market_context_high->index_1h` score `-0.1948` n `235` status `ready` deltaP `7.25` edge `0.0` maxDD `-0.8642`
- `market_context_high->fx_1h` score `-0.362` n `235` status `ready` deltaP `2.7895` edge `-0.0006` maxDD `-0.486`
- `news_risk_high->index_1h` score `-0.4174` n `74` status `ready` deltaP `-3.7506` edge `-0.0013` maxDD `-0.1763`
- `news_risk_high->crypto_alt_1h` score `-0.4385` n `74` status `ready` deltaP `3.1559` edge `0.0213` maxDD `-3.8849`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

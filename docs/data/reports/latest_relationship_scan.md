# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-19T17:52:32.250957+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `9179`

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

- `news_risk_high->unknown_4h` score `775.4978` n `46` status `ready` deltaP `8.5698` edge `64.5749` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `234.8426` n `39` status `ready` deltaP `-1.6264` edge `19.5908` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `49.1958` n `46` status `ready` deltaP `9.1122` edge `4.056` maxDD `-0.7014`
- `market_context_high->unknown_1h` score `31.7414` n `37` status `ready` deltaP `5.9395` edge `2.6247` maxDD `-0.5344`
- `news_risk_high->fx_4h` score `1.2649` n `46` status `ready` deltaP `20.2545` edge `0.005` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `1.0584` n `39` status `ready` deltaP `25.6233` edge `-0.0089` maxDD `-0.4321`
- `market_context_high->commodity_1h` score `0.9745` n `37` status `ready` deltaP `11.1143` edge `0.0239` maxDD `-0.3427`
- `news_risk_high->metal_1h` score `0.7316` n `46` status `ready` deltaP `12.5944` edge `0.0027` maxDD `-0.056`
- `news_risk_high->metal_4h` score `0.3089` n `46` status `ready` deltaP `8.2781` edge `0.0089` maxDD `-0.0677`
- `news_risk_high->commodity_4h` score `0.2886` n `46` status `ready` deltaP `11.9764` edge `-0.0097` maxDD `-0.3182`
- `market_context_high->fx_1h` score `-0.3644` n `37` status `ready` deltaP `1.2017` edge `-0.0083` maxDD `-0.3812`
- `market_context_high->crypto_alt_1h` score `-0.4631` n `37` status `ready` deltaP `9.3098` edge `-0.0699` maxDD `-2.4563`
- `news_risk_high->fx_1h` score `-0.6476` n `46` status `ready` deltaP `-6.6714` edge `0.0001` maxDD `-0.0917`
- `market_context_high->equity_1h` score `-1.4208` n `37` status `ready` deltaP `-1.9339` edge `-0.0622` maxDD `-1.7978`
- `news_risk_high->index_1h` score `-1.6297` n `46` status `ready` deltaP `-12.1388` edge `-0.0067` maxDD `-0.1878`
- `market_context_high->metal_1h` score `-1.6361` n `37` status `ready` deltaP `-12.6113` edge `-0.0119` maxDD `-0.5626`
- `market_context_high->index_1h` score `-1.8628` n `37` status `ready` deltaP `-15.6053` edge `-0.0099` maxDD `-0.3039`
- `news_risk_high->commodity_1h` score `-2.0029` n `46` status `ready` deltaP `-16.2653` edge `-0.0057` maxDD `-0.222`
- `news_risk_high->equity_1h` score `-2.8019` n `46` status `ready` deltaP `-12.5097` edge `-0.078` maxDD `-1.7673`
- `news_risk_high->fx_24h` score `-2.8966` n `39` status `ready` deltaP `-15.6424` edge `-0.0285` maxDD `-1.3545`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

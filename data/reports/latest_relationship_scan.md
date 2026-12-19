# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-19T19:52:28.707834+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `9153`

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

- `news_risk_high->unknown_4h` score `776.105` n `46` status `ready` deltaP `8.5698` edge `64.6255` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `230.8298` n `39` status `ready` deltaP `-1.6264` edge `19.2564` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `49.3398` n `46` status `ready` deltaP `8.9625` edge `4.069` maxDD `-0.7014`
- `market_context_high->unknown_1h` score `16.6565` n `45` status `ready` deltaP `8.6727` edge `1.3494` maxDD `-0.5344`
- `news_risk_high->fx_4h` score `1.2649` n `46` status `ready` deltaP `20.2545` edge `0.005` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `1.0775` n `39` status `ready` deltaP `25.7966` edge `-0.0076` maxDD `-0.4321`
- `news_risk_high->metal_1h` score `0.7076` n `46` status `ready` deltaP `12.295` edge `0.0027` maxDD `-0.056`
- `market_context_high->commodity_4h` score `0.7018` n `33` status `ready` deltaP `3.0211` edge `0.0623` maxDD `-0.2499`
- `market_context_high->commodity_1h` score `0.6488` n `45` status `ready` deltaP `8.9521` edge `0.0195` maxDD `-0.3427`
- `news_risk_high->metal_4h` score `0.3723` n `46` status `ready` deltaP `9.0403` edge `0.0091` maxDD `-0.0677`
- `news_risk_high->commodity_4h` score `0.2648` n `46` status `ready` deltaP `11.5191` edge `-0.0097` maxDD `-0.3182`
- `market_context_high->equity_4h` score `-0.0212` n `33` status `ready` deltaP `-7.3079` edge `0.1206` maxDD `-1.8916`
- `market_context_high->fx_4h` score `-0.024` n `33` status `ready` deltaP `6.9476` edge `-0.0025` maxDD `-0.4183`
- `market_context_high->fx_1h` score `-0.3489` n `45` status `ready` deltaP `1.2608` edge `-0.0067` maxDD `-0.3812`
- `news_risk_high->fx_1h` score `-0.632` n `46` status `ready` deltaP `-6.372` edge `0.0001` maxDD `-0.0917`
- `market_context_high->crypto_alt_1h` score `-0.856` n `45` status `ready` deltaP `9.8503` edge `-0.0659` maxDD `-3.3549`
- `market_context_high->metal_1h` score `-1.1014` n `45` status `ready` deltaP `-6.3041` edge `-0.0091` maxDD `-0.5858`
- `market_context_high->index_4h` score `-1.1527` n `33` status `ready` deltaP `-8.3565` edge `0.0167` maxDD `-0.2307`
- `news_risk_high->index_1h` score `-1.6057` n `46` status `ready` deltaP `-11.8394` edge `-0.0067` maxDD `-0.1878`
- `market_context_high->equity_1h` score `-1.7969` n `45` status `ready` deltaP `-4.4278` edge `-0.0623` maxDD `-1.967`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

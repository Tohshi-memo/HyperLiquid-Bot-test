# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T02:07:30.973956+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `8395`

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

- `news_risk_high->unknown_4h` score `772.3276` n `46` status `ready` deltaP `9.6368` edge `64.3036` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `221.617` n `39` status `ready` deltaP `-2.8312` edge `18.4967` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `49.5295` n `46` status `ready` deltaP `8.5134` edge `4.0878` maxDD `-0.7014`
- `market_context_high->commodity_4h` score `1.487` n `58` status `ready` deltaP `16.5265` edge `0.0377` maxDD `-0.2499`
- `news_risk_high->commodity_24h` score `1.2865` n `39` status `ready` deltaP `29.0064` edge `-0.0022` maxDD `-0.4321`
- `news_risk_high->fx_4h` score `1.2649` n `46` status `ready` deltaP `20.2545` edge `0.005` maxDD `-0.1029`
- `news_risk_high->metal_1h` score `0.7423` n `46` status `ready` deltaP `12.7441` edge `0.0026` maxDD `-0.056`
- `market_context_high->commodity_1h` score `0.5193` n `70` status `ready` deltaP `8.3533` edge `0.0127` maxDD `-0.3427`
- `news_risk_high->metal_4h` score `0.3613` n `46` status `ready` deltaP `8.8879` edge `0.0092` maxDD `-0.0677`
- `market_context_high->fx_4h` score `0.2516` n `58` status `ready` deltaP `11.8587` edge `0.0001` maxDD `-0.4183`
- `news_risk_high->commodity_4h` score `0.2126` n `46` status `ready` deltaP `10.6045` edge `-0.0103` maxDD `-0.3182`
- `market_context_high->fx_1h` score `-0.3544` n `70` status `ready` deltaP `0.7485` edge `-0.004` maxDD `-0.3812`
- `news_risk_high->fx_1h` score `-0.6001` n `46` status `ready` deltaP `-5.7732` edge `0.0002` maxDD `-0.0917`
- `market_context_high->crypto_alt_1h` score `-0.7582` n `70` status `ready` deltaP `6.8435` edge `-0.0353` maxDD `-3.5473`
- `market_context_high->index_4h` score `-0.8327` n `58` status `ready` deltaP `-4.9253` edge `0.0044` maxDD `-0.2659`
- `market_context_high->metal_1h` score `-0.9219` n `70` status `ready` deltaP `-4.5851` edge `-0.0056` maxDD `-0.5858`
- `market_context_high->equity_4h` score `-1.227` n `58` status `ready` deltaP `-7.2119` edge `-0.0044` maxDD `-2.386`
- `news_risk_high->index_1h` score `-1.5578` n `46` status `ready` deltaP `-11.2406` edge `-0.0067` maxDD `-0.1878`
- `market_context_high->index_1h` score `-1.5684` n `70` status `ready` deltaP `-11.1163` edge `-0.0068` maxDD `-0.3165`
- `market_context_high->equity_1h` score `-1.8526` n `70` status `ready` deltaP `-6.219` edge `-0.055` maxDD `-1.967`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

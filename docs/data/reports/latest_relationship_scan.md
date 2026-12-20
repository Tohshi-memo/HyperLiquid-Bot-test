# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T01:52:34.024536+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `8413`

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

- `news_risk_high->unknown_4h` score `772.301` n `46` status `ready` deltaP `9.4844` edge `64.3024` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `221.7082` n `39` status `ready` deltaP `-2.8312` edge `18.5043` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `49.5295` n `46` status `ready` deltaP `8.5134` edge `4.0878` maxDD `-0.7014`
- `market_context_high->commodity_4h` score `1.4531` n `57` status `ready` deltaP `15.9821` edge `0.0385` maxDD `-0.2499`
- `news_risk_high->commodity_24h` score `1.2752` n `39` status `ready` deltaP `28.8328` edge `-0.0025` maxDD `-0.4321`
- `news_risk_high->fx_4h` score `1.2649` n `46` status `ready` deltaP `20.2545` edge `0.005` maxDD `-0.1029`
- `news_risk_high->metal_1h` score `0.7304` n `46` status `ready` deltaP `12.5944` edge `0.0026` maxDD `-0.056`
- `market_context_high->commodity_1h` score `0.5924` n `69` status `ready` deltaP `9.2229` edge `0.013` maxDD `-0.3427`
- `news_risk_high->metal_4h` score `0.3479` n `46` status `ready` deltaP `8.7355` edge `0.0091` maxDD `-0.0677`
- `market_context_high->fx_4h` score `0.3122` n `57` status `ready` deltaP `13.0082` edge `0.0002` maxDD `-0.4183`
- `news_risk_high->commodity_4h` score `0.2126` n `46` status `ready` deltaP `10.6045` edge `-0.0103` maxDD `-0.3182`
- `market_context_high->fx_1h` score `-0.3253` n `69` status `ready` deltaP `1.3234` edge `-0.0041` maxDD `-0.3812`
- `market_context_high->crypto_alt_1h` score `-0.392` n `69` status `ready` deltaP `7.5219` edge `-0.0269` maxDD `-3.5473`
- `news_risk_high->fx_1h` score `-0.6079` n `46` status `ready` deltaP `-5.9229` edge `0.0002` maxDD `-0.0917`
- `market_context_high->index_4h` score `-0.7935` n `57` status `ready` deltaP `-4.2309` edge `0.0048` maxDD `-0.2659`
- `market_context_high->metal_1h` score `-0.8809` n `69` status `ready` deltaP `-4.0723` edge `-0.0056` maxDD `-0.5858`
- `market_context_high->equity_4h` score `-1.1643` n `57` status `ready` deltaP `-6.5174` edge `-0.001` maxDD `-2.386`
- `market_context_high->index_1h` score `-1.5311` n `69` status `ready` deltaP `-10.6656` edge `-0.0067` maxDD `-0.3165`
- `news_risk_high->index_1h` score `-1.5698` n `46` status `ready` deltaP `-11.3903` edge `-0.0067` maxDD `-0.1878`
- `market_context_high->equity_1h` score `-1.801` n `69` status `ready` deltaP `-5.6647` edge `-0.0544` maxDD `-1.967`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

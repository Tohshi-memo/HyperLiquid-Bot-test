# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-19T19:07:51.045447+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `9083`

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

- `news_risk_high->unknown_4h` score `775.8302` n `46` status `ready` deltaP `8.5698` edge `64.6026` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `232.583` n `39` status `ready` deltaP `-1.6264` edge `19.4025` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `49.293` n `46` status `ready` deltaP `8.9625` edge `4.0651` maxDD `-0.7014`
- `market_context_high->unknown_1h` score `18.8207` n `42` status `ready` deltaP `7.7203` edge `1.5361` maxDD `-0.5344`
- `news_risk_high->fx_4h` score `1.2649` n `46` status `ready` deltaP `20.2545` edge `0.005` maxDD `-0.1029`
- `market_context_high->equity_4h` score `1.1216` n `30` status `ready` deltaP `-2.4594` edge `0.1652` maxDD `-1.4268`
- `news_risk_high->commodity_24h` score `1.0767` n `39` status `ready` deltaP `25.7966` edge `-0.0077` maxDD `-0.4321`
- `market_context_high->commodity_1h` score `0.8323` n `42` status `ready` deltaP `11.0066` edge `0.0211` maxDD `-0.3427`
- `news_risk_high->metal_1h` score `0.7435` n `46` status `ready` deltaP `12.7441` edge `0.0027` maxDD `-0.056`
- `market_context_high->commodity_4h` score `0.4659` n `30` status `ready` deltaP `2.1138` edge `0.0696` maxDD `-0.2499`
- `news_risk_high->metal_4h` score `0.3723` n `46` status `ready` deltaP `9.0403` edge `0.0091` maxDD `-0.0677`
- `news_risk_high->commodity_4h` score `0.2814` n `46` status `ready` deltaP `11.824` edge `-0.0096` maxDD `-0.3182`
- `market_context_high->fx_4h` score `-0.2374` n `30` status `ready` deltaP `3.0082` edge `-0.0036` maxDD `-0.4183`
- `market_context_high->fx_1h` score `-0.2852` n `42` status `ready` deltaP `2.5307` edge `-0.007` maxDD `-0.3812`
- `market_context_high->index_4h` score `-0.5799` n `30` status `ready` deltaP `-3.811` edge `0.0211` maxDD `-0.1883`
- `news_risk_high->fx_1h` score `-0.632` n `46` status `ready` deltaP `-6.372` edge `0.0001` maxDD `-0.0917`
- `market_context_high->crypto_alt_1h` score `-0.8111` n `42` status `ready` deltaP `6.9932` edge `-0.0795` maxDD `-3.3549`
- `market_context_high->metal_1h` score `-1.3985` n `42` status `ready` deltaP `-9.8232` edge `-0.0104` maxDD `-0.5858`
- `news_risk_high->index_1h` score `-1.6177` n `46` status `ready` deltaP `-11.9891` edge `-0.0067` maxDD `-0.1878`
- `news_risk_high->commodity_1h` score `-1.9909` n `46` status `ready` deltaP `-16.1156` edge `-0.0057` maxDD `-0.222`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

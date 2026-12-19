# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-19T16:22:25.663847+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `64`

- Symbol pattern count: `7179`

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

- `news_risk_high->unknown_4h` score `775.0668` n `46` status `ready` deltaP `8.4173` edge `64.54` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `237.6662` n `39` status `ready` deltaP `-1.6264` edge `19.8261` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `49.2641` n `46` status `ready` deltaP `9.2619` edge `4.0607` maxDD `-0.7014`
- `market_context_high->unknown_1h` score `33.9637` n `36` status `ready` deltaP `5.6387` edge `2.8119` maxDD `-0.5344`
- `news_risk_high->fx_4h` score `1.2661` n `46` status `ready` deltaP `20.2545` edge `0.0051` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `1.0067` n `39` status `ready` deltaP `24.93` edge `-0.0109` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `0.8265` n `36` status `ready` deltaP `16.2176` edge `-0.0126` maxDD `-0.7979`
- `market_context_high->commodity_1h` score `0.7818` n `36` status `ready` deltaP `12.6913` edge `0.0324` maxDD `-0.3427`
- `news_risk_high->metal_1h` score `0.7184` n `46` status `ready` deltaP `12.4447` edge `0.0026` maxDD `-0.056`
- `news_risk_high->commodity_4h` score `0.287` n `46` status `ready` deltaP `11.9764` edge `-0.0099` maxDD `-0.3182`
- `news_risk_high->metal_4h` score `0.2699` n `46` status `ready` deltaP `7.8208` edge `0.0087` maxDD `-0.0677`
- `news_risk_high->fx_1h` score `-0.6398` n `46` status `ready` deltaP `-6.5217` edge `0.0001` maxDD `-0.0917`
- `market_context_high->fx_1h` score `-0.8916` n `36` status `ready` deltaP `-2.7778` edge `-0.0092` maxDD `-0.3931`
- `market_context_high->equity_1h` score `-0.9501` n `36` status `ready` deltaP `-3.2102` edge `-0.0571` maxDD `-1.7978`
- `market_context_high->index_1h` score `-1.6133` n `36` status `ready` deltaP `-14.5542` edge `-0.0093` maxDD `-0.2493`
- `news_risk_high->index_1h` score `-1.6297` n `46` status `ready` deltaP `-12.1388` edge `-0.0067` maxDD `-0.1878`
- `market_context_high->metal_1h` score `-1.7541` n `36` status `ready` deltaP `-11.7099` edge `-0.0115` maxDD `-0.5285`
- `news_risk_high->commodity_1h` score `-2.0197` n `46` status `ready` deltaP `-16.415` edge `-0.0061` maxDD `-0.222`
- `market_context_high->crypto_major_1h` score `-2.4573` n `36` status `ready` deltaP `-7.2023` edge `-0.0795` maxDD `-2.8474`
- `news_risk_high->equity_1h` score `-2.8055` n `46` status `ready` deltaP `-12.5097` edge `-0.0783` maxDD `-1.7673`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

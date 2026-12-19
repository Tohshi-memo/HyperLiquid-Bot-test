# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-19T17:37:33.606109+00:00`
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

- `news_risk_high->unknown_4h` score `775.4498` n `46` status `ready` deltaP `8.5698` edge `64.5709` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `235.2998` n `39` status `ready` deltaP `-1.6264` edge `19.6289` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `49.2125` n `46` status `ready` deltaP `9.2619` edge `4.0564` maxDD `-0.7014`
- `market_context_high->unknown_1h` score `34.8805` n `36` status `ready` deltaP `5.6387` edge `2.8883` maxDD `-0.5344`
- `news_risk_high->fx_4h` score `1.2649` n `46` status `ready` deltaP `20.2545` edge `0.005` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `1.1127` n `36` status `ready` deltaP `12.6913` edge `0.0249` maxDD `-0.3427`
- `news_risk_high->commodity_24h` score `1.0455` n `39` status `ready` deltaP `25.45` edge `-0.0094` maxDD `-0.4321`
- `news_risk_high->metal_1h` score `0.7184` n `46` status `ready` deltaP `12.4447` edge `0.0026` maxDD `-0.056`
- `news_risk_high->metal_4h` score `0.2955` n `46` status `ready` deltaP `8.1257` edge `0.0088` maxDD `-0.0677`
- `news_risk_high->commodity_4h` score `0.2807` n `46` status `ready` deltaP `11.824` edge `-0.0097` maxDD `-0.3182`
- `market_context_high->crypto_alt_1h` score `-0.1379` n `36` status `ready` deltaP `10.9614` edge `-0.0522` maxDD `-1.7512`
- `market_context_high->fx_1h` score `-0.4363` n `36` status `ready` deltaP `-0.1497` edge `-0.0085` maxDD `-0.3812`
- `news_risk_high->fx_1h` score `-0.6476` n `46` status `ready` deltaP `-6.6714` edge `0.0001` maxDD `-0.0917`
- `market_context_high->equity_1h` score `-1.267` n `36` status `ready` deltaP `-0.5821` edge `-0.0584` maxDD `-1.7978`
- `market_context_high->metal_1h` score `-1.5614` n `36` status `ready` deltaP `-11.7099` edge `-0.0119` maxDD `-0.5457`
- `news_risk_high->index_1h` score `-1.6297` n `46` status `ready` deltaP `-12.1388` edge `-0.0067` maxDD `-0.1878`
- `market_context_high->index_1h` score `-1.7228` n `36` status `ready` deltaP `-14.5542` edge `-0.0096` maxDD `-0.2883`
- `news_risk_high->commodity_1h` score `-2.0149` n `46` status `ready` deltaP `-16.415` edge `-0.0057` maxDD `-0.222`
- `market_context_high->crypto_major_1h` score `-2.8091` n `36` status `ready` deltaP `-7.2023` edge `-0.0968` maxDD `-3.8091`
- `news_risk_high->equity_1h` score `-2.8162` n `46` status `ready` deltaP `-12.6594` edge `-0.0782` maxDD `-1.7673`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

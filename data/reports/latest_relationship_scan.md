# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-19T15:37:43.967771+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `64`

- Symbol pattern count: `7011`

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

- `news_risk_high->unknown_4h` score `796.9072` n `45` status `ready` deltaP `8.2723` edge `66.361` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `232.4018` n `39` status `ready` deltaP `-1.6264` edge `19.3874` maxDD `-0.1125`
- `market_context_high->unknown_1h` score `111.6025` n `36` status `ready` deltaP `5.6387` edge `9.2818` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `44.8421` n `46` status `ready` deltaP `9.2619` edge `3.6922` maxDD `-0.7014`
- `news_risk_high->fx_4h` score `1.2173` n `45` status `ready` deltaP `19.6748` edge `0.0049` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `1.1355` n `36` status `ready` deltaP `12.6913` edge `0.0268` maxDD `-0.3427`
- `news_risk_high->commodity_24h` score `0.9719` n `39` status `ready` deltaP `24.4101` edge `-0.0119` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `0.8481` n `36` status `ready` deltaP `16.2176` edge `-0.0108` maxDD `-0.7979`
- `news_risk_high->metal_1h` score `0.7184` n `46` status `ready` deltaP `12.4447` edge `0.0026` maxDD `-0.056`
- `news_risk_high->metal_4h` score `0.4053` n `45` status `ready` deltaP `8.8685` edge `0.0088` maxDD `-0.0654`
- `news_risk_high->commodity_4h` score `0.2499` n `45` status `ready` deltaP `11.3076` edge `-0.0102` maxDD `-0.3182`
- `news_risk_high->fx_1h` score `-0.6234` n `46` status `ready` deltaP `-6.2223` edge `0.0002` maxDD `-0.0917`
- `market_context_high->equity_1h` score `-1.0128` n `36` status `ready` deltaP `-3.2102` edge `-0.0568` maxDD `-1.7978`
- `market_context_high->fx_1h` score `-1.3258` n `36` status `ready` deltaP `-8.0339` edge `-0.0102` maxDD `-0.4049`
- `news_risk_high->index_1h` score `-1.6297` n `46` status `ready` deltaP `-12.1388` edge `-0.0067` maxDD `-0.1878`
- `market_context_high->index_1h` score `-1.7133` n `36` status `ready` deltaP `-14.5542` edge `-0.0093` maxDD `-0.2493`
- `market_context_high->metal_1h` score `-1.7517` n `36` status `ready` deltaP `-11.7099` edge `-0.0113` maxDD `-0.5285`
- `news_risk_high->commodity_1h` score `-2.0161` n `46` status `ready` deltaP `-16.415` edge `-0.0058` maxDD `-0.222`
- `news_risk_high->equity_1h` score `-2.8055` n `46` status `ready` deltaP `-12.5097` edge `-0.0783` maxDD `-1.7673`
- `news_risk_high->fx_24h` score `-2.8604` n `39` status `ready` deltaP `-15.2958` edge `-0.0278` maxDD `-1.3545`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-19T15:52:26.896324+00:00`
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

- `news_risk_high->unknown_4h` score `775.0632` n `46` status `ready` deltaP `8.4173` edge `64.5397` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `238.5914` n `39` status `ready` deltaP `-1.6264` edge `19.9032` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `49.3001` n `46` status `ready` deltaP `9.2619` edge `4.0637` maxDD `-0.7014`
- `market_context_high->unknown_1h` score `33.3325` n `36` status `ready` deltaP `5.6387` edge `2.7593` maxDD `-0.5344`
- `news_risk_high->fx_4h` score `1.2661` n `46` status `ready` deltaP `20.2545` edge `0.0051` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `1.1511` n `36` status `ready` deltaP `12.6913` edge `0.0281` maxDD `-0.3427`
- `news_risk_high->commodity_24h` score `0.9832` n `39` status `ready` deltaP `24.5834` edge `-0.0116` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `0.8325` n `36` status `ready` deltaP `16.2176` edge `-0.0121` maxDD `-0.7979`
- `news_risk_high->metal_1h` score `0.7184` n `46` status `ready` deltaP `12.4447` edge `0.0026` maxDD `-0.056`
- `news_risk_high->commodity_4h` score `0.2965` n `46` status `ready` deltaP `12.1289` edge `-0.0097` maxDD `-0.3182`
- `news_risk_high->metal_4h` score `0.2577` n `46` status `ready` deltaP `7.6684` edge `0.0087` maxDD `-0.0677`
- `news_risk_high->fx_1h` score `-0.6242` n `46` status `ready` deltaP `-6.2223` edge `0.0001` maxDD `-0.0917`
- `market_context_high->equity_1h` score `-1.0065` n `36` status `ready` deltaP `-3.2102` edge `-0.056` maxDD `-1.7978`
- `market_context_high->index_1h` score `-1.0812` n `36` status `ready` deltaP `-14.5542` edge `-0.0093` maxDD `-0.2493`
- `market_context_high->fx_1h` score `-1.3246` n `36` status `ready` deltaP `-8.0339` edge `-0.0101` maxDD `-0.4049`
- `news_risk_high->index_1h` score `-1.6297` n `46` status `ready` deltaP `-12.1388` edge `-0.0067` maxDD `-0.1878`
- `market_context_high->metal_1h` score `-1.7541` n `36` status `ready` deltaP `-11.7099` edge `-0.0115` maxDD `-0.5285`
- `news_risk_high->commodity_1h` score `-2.0173` n `46` status `ready` deltaP `-16.415` edge `-0.0059` maxDD `-0.222`
- `market_context_high->crypto_major_1h` score `-2.7083` n `36` status `ready` deltaP `-7.2023` edge `-0.0911` maxDD `-3.5928`
- `news_risk_high->equity_1h` score `-2.8067` n `46` status `ready` deltaP `-12.5097` edge `-0.0784` maxDD `-1.7673`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

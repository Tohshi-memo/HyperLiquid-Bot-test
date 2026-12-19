# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-19T17:07:27.806286+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `9171`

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

- `news_risk_high->unknown_4h` score `775.3166` n `46` status `ready` deltaP `8.5698` edge `64.5598` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `236.2286` n `39` status `ready` deltaP `-1.6264` edge `19.7063` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `49.2665` n `46` status `ready` deltaP `9.4116` edge `4.0599` maxDD `-0.7014`
- `market_context_high->unknown_1h` score `33.9275` n `36` status `ready` deltaP `3.0107` edge `2.8264` maxDD `-0.5344`
- `news_risk_high->fx_4h` score `1.2649` n `46` status `ready` deltaP `20.2545` edge `0.005` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `1.0431` n `39` status `ready` deltaP `25.45` edge `-0.0097` maxDD `-0.4321`
- `news_risk_high->metal_1h` score `0.7184` n `46` status `ready` deltaP `12.4447` edge `0.0026` maxDD `-0.056`
- `market_context_high->commodity_1h` score `0.6991` n `36` status `ready` deltaP `12.6913` edge `0.0218` maxDD `-0.3427`
- `market_context_high->crypto_alt_1h` score `0.3429` n `36` status `ready` deltaP `13.5895` edge `-0.02` maxDD `-0.7979`
- `news_risk_high->commodity_4h` score `0.2901` n `46` status `ready` deltaP `11.9764` edge `-0.0095` maxDD `-0.3182`
- `news_risk_high->metal_4h` score `0.2833` n `46` status `ready` deltaP `7.9733` edge `0.0088` maxDD `-0.0677`
- `market_context_high->fx_1h` score `-0.2483` n `36` status `ready` deltaP `5.1065` edge `-0.0083` maxDD `-0.3812`
- `news_risk_high->fx_1h` score `-0.6639` n `46` status `ready` deltaP `-6.9708` edge `0.0` maxDD `-0.0917`
- `market_context_high->equity_1h` score `-0.808` n `36` status `ready` deltaP `-0.5821` edge `-0.0564` maxDD `-1.7978`
- `market_context_high->metal_1h` score `-1.5993` n `36` status `ready` deltaP `-11.7099` edge `-0.0111` maxDD `-0.5285`
- `market_context_high->index_1h` score `-1.613` n `36` status `ready` deltaP `-14.5542` edge `-0.0092` maxDD `-0.2554`
- `news_risk_high->index_1h` score `-1.6309` n `46` status `ready` deltaP `-12.1388` edge `-0.0068` maxDD `-0.1878`
- `news_risk_high->commodity_1h` score `-2.0125` n `46` status `ready` deltaP `-16.415` edge `-0.0055` maxDD `-0.222`
- `market_context_high->crypto_major_1h` score `-2.2388` n `36` status `ready` deltaP `-7.2023` edge `-0.0656` maxDD `-2.5028`
- `news_risk_high->equity_1h` score `-2.8186` n `46` status `ready` deltaP `-12.6594` edge `-0.0784` maxDD `-1.7673`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

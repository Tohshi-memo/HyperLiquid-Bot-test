# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T06:07:31.904826+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `8277`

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

- `news_risk_high->unknown_4h` score `796.3774` n `46` status `ready` deltaP `10.0942` edge `66.3047` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `243.9478` n `39` status `ready` deltaP `-2.8312` edge `20.3576` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `55.2595` n `46` status `ready` deltaP `8.214` edge `4.5673` maxDD `-0.7014`
- `news_risk_high->commodity_24h` score `1.4162` n `39` status `ready` deltaP `30.5689` edge `0.004` maxDD `-0.4321`
- `news_risk_high->fx_4h` score `1.2685` n `46` status `ready` deltaP `20.2545` edge `0.0053` maxDD `-0.1029`
- `news_risk_high->metal_1h` score `0.795` n `46` status `ready` deltaP `13.3429` edge `0.003` maxDD `-0.056`
- `news_risk_high->metal_4h` score `0.5074` n `46` status `ready` deltaP `10.5647` edge `0.0102` maxDD `-0.0677`
- `news_risk_high->commodity_4h` score `0.2886` n `46` status `ready` deltaP `11.9764` edge `-0.0097` maxDD `-0.3182`
- `market_context_high->commodity_1h` score `-0.1187` n `84` status `ready` deltaP `4.0134` edge `0.0093` maxDD `-0.3427`
- `market_context_high->commodity_4h` score `-0.1852` n `72` status `ready` deltaP `4.4885` edge `0.0247` maxDD `-0.2713`
- `news_risk_high->fx_1h` score `-0.5682` n `46` status `ready` deltaP `-5.1744` edge `0.0003` maxDD `-0.0917`
- `market_context_high->fx_1h` score `-0.9374` n `84` status `ready` deltaP `-4.6051` edge `-0.0046` maxDD `-0.4251`
- `market_context_high->fx_4h` score `-1.2239` n `72` status `ready` deltaP `-0.8807` edge `-0.0036` maxDD `-0.4016`
- `market_context_high->metal_1h` score `-1.4171` n `84` status `ready` deltaP `-5.653` edge `-0.0051` maxDD `-0.6911`
- `news_risk_high->index_1h` score `-1.5063` n `46` status `ready` deltaP `-10.6418` edge `-0.0064` maxDD `-0.1878`
- `market_context_high->index_4h` score `-1.571` n `72` status `ready` deltaP `-14.6511` edge `-0.0018` maxDD `-0.4881`
- `market_context_high->index_1h` score `-1.6028` n `84` status `ready` deltaP `-11.4699` edge `-0.0066` maxDD `-0.3732`
- `market_context_high->crypto_alt_1h` score `-1.8109` n `84` status `ready` deltaP `1.6396` edge `-0.0595` maxDD `-4.8541`
- `news_risk_high->commodity_1h` score `-1.9778` n `46` status `ready` deltaP `-15.9659` edge `-0.0056` maxDD `-0.222`
- `news_risk_high->crypto_major_4h` score `-2.3469` n `46` status `ready` deltaP `6.0644` edge `-0.1642` maxDD `-10.1694`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T07:37:32.612687+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `8235`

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

- `news_risk_high->unknown_4h` score `799.5691` n `46` status `ready` deltaP `10.8563` edge `66.5656` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `344.4358` n `39` status `ready` deltaP `-2.8312` edge `28.7316` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `55.2151` n `46` status `ready` deltaP `8.0643` edge `4.5646` maxDD `-0.7014`
- `news_risk_high->commodity_24h` score `1.4341` n `39` status `ready` deltaP `30.5689` edge `0.0063` maxDD `-0.4321`
- `news_risk_high->fx_4h` score `1.2709` n `46` status `ready` deltaP `20.2545` edge `0.0055` maxDD `-0.1029`
- `news_risk_high->metal_1h` score `0.7819` n `46` status `ready` deltaP `13.1932` edge `0.0029` maxDD `-0.056`
- `news_risk_high->metal_4h` score `0.4952` n `46` status `ready` deltaP `10.4123` edge `0.0102` maxDD `-0.0677`
- `news_risk_high->commodity_4h` score `0.2894` n `46` status `ready` deltaP `11.9764` edge `-0.0096` maxDD `-0.3182`
- `market_context_high->commodity_1h` score `-0.2367` n `87` status `ready` deltaP `1.1253` edge `0.0081` maxDD `-0.3427`
- `news_risk_high->fx_1h` score `-0.5993` n `46` status `ready` deltaP `-5.7732` edge `0.0003` maxDD `-0.0917`
- `market_context_high->commodity_4h` score `-0.7109` n `75` status `ready` deltaP `2.2662` edge `0.0223` maxDD `-0.3987`
- `market_context_high->fx_1h` score `-0.7339` n `87` status `ready` deltaP `-2.1251` edge `-0.0043` maxDD `-0.415`
- `market_context_high->crypto_alt_1h` score `-1.1389` n `87` status `ready` deltaP `0.8741` edge `-0.0495` maxDD `-4.8541`
- `market_context_high->metal_1h` score `-1.2687` n `87` status `ready` deltaP `-3.8733` edge `-0.0046` maxDD `-0.6911`
- `market_context_high->index_4h` score `-1.3383` n `75` status `ready` deltaP `-10.1911` edge `-0.0017` maxDD `-0.4881`
- `news_risk_high->index_1h` score `-1.4943` n `46` status `ready` deltaP `-10.4921` edge `-0.0064` maxDD `-0.1878`
- `market_context_high->index_1h` score `-1.5173` n `87` status `ready` deltaP `-10.4171` edge `-0.0065` maxDD `-0.3732`
- `market_context_high->fx_4h` score `-1.728` n `75` status `ready` deltaP `-2.9918` edge `-0.0053` maxDD `-0.5006`
- `news_risk_high->commodity_1h` score `-1.9646` n `46` status `ready` deltaP `-15.8162` edge `-0.0055` maxDD `-0.222`
- `news_risk_high->crypto_major_4h` score `-2.4725` n `46` status `ready` deltaP `5.1497` edge `-0.1742` maxDD `-10.1694`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

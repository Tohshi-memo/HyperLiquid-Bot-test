# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T01:07:33.302819+00:00`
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

- `news_risk_high->unknown_4h` score `772.2128` n `46` status `ready` deltaP `9.0271` edge `64.2981` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `222.0161` n `39` status `ready` deltaP `-2.6576` edge `18.5288` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `49.617` n `46` status `ready` deltaP `8.9625` edge `4.0921` maxDD `-0.7014`
- `market_context_high->commodity_4h` score `1.3489` n `54` status `ready` deltaP `14.3801` edge `0.0405` maxDD `-0.2499`
- `news_risk_high->commodity_24h` score `1.2395` n `39` status `ready` deltaP `28.312` edge `-0.0036` maxDD `-0.4321`
- `news_risk_high->fx_4h` score `1.2283` n `46` status `ready` deltaP `19.7971` edge `0.005` maxDD `-0.1029`
- `news_risk_high->metal_1h` score `0.7064` n `46` status `ready` deltaP `12.295` edge `0.0026` maxDD `-0.056`
- `market_context_high->commodity_1h` score `0.6025` n `66` status `ready` deltaP `9.2588` edge `0.0136` maxDD `-0.3427`
- `market_context_high->fx_4h` score `0.481` n `54` status `ready` deltaP `16.2545` edge `0.0002` maxDD `-0.4183`
- `news_risk_high->metal_4h` score `0.3089` n `46` status `ready` deltaP `8.2781` edge `0.0089` maxDD `-0.0677`
- `news_risk_high->commodity_4h` score `0.2205` n `46` status `ready` deltaP `10.7569` edge `-0.0103` maxDD `-0.3182`
- `market_context_high->crypto_alt_1h` score `-0.2747` n `66` status `ready` deltaP `9.8576` edge `-0.0151` maxDD `-3.5473`
- `market_context_high->fx_1h` score `-0.3013` n `66` status `ready` deltaP `1.8146` edge `-0.0043` maxDD `-0.3812`
- `news_risk_high->fx_1h` score `-0.6242` n `46` status `ready` deltaP `-6.2223` edge `0.0001` maxDD `-0.0917`
- `market_context_high->index_4h` score `-0.6644` n `54` status `ready` deltaP `-1.9591` edge `0.0062` maxDD `-0.2659`
- `market_context_high->metal_1h` score `-0.7386` n `66` status `ready` deltaP `-2.2637` edge `-0.0058` maxDD `-0.5858`
- `market_context_high->equity_4h` score `-0.9573` n `54` status `ready` deltaP `-4.2457` edge `0.0104` maxDD `-2.386`
- `market_context_high->index_1h` score `-1.5235` n `66` status `ready` deltaP `-10.5698` edge `-0.0067` maxDD `-0.3165`
- `news_risk_high->index_1h` score `-1.5937` n `46` status `ready` deltaP `-11.6897` edge `-0.0067` maxDD `-0.1878`
- `market_context_high->equity_1h` score `-1.6602` n `66` status `ready` deltaP `-3.874` edge `-0.0546` maxDD `-1.967`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

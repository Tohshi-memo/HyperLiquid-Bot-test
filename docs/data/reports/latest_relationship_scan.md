# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T00:52:22.871101+00:00`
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

- `news_risk_high->unknown_4h` score `772.1958` n `46` status `ready` deltaP `8.8746` edge `64.2977` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `222.1476` n `39` status `ready` deltaP `-2.484` edge `18.5386` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `49.695` n `46` status `ready` deltaP `9.1122` edge `4.0976` maxDD `-0.7014`
- `market_context_high->commodity_4h` score `1.3046` n `53` status `ready` deltaP `13.7511` edge `0.041` maxDD `-0.2499`
- `news_risk_high->fx_4h` score `1.2283` n `46` status `ready` deltaP `19.7971` edge `0.005` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `1.2274` n `39` status `ready` deltaP `28.1384` edge `-0.004` maxDD `-0.4321`
- `news_risk_high->metal_1h` score `0.6944` n `46` status `ready` deltaP `12.1453` edge `0.0026` maxDD `-0.056`
- `market_context_high->commodity_1h` score `0.5576` n `65` status `ready` deltaP `8.6527` edge `0.0139` maxDD `-0.3427`
- `market_context_high->fx_4h` score `0.5501` n `53` status `ready` deltaP `17.5822` edge `0.0002` maxDD `-0.4183`
- `news_risk_high->metal_4h` score `0.2967` n `46` status `ready` deltaP `8.1257` edge `0.0089` maxDD `-0.0677`
- `news_risk_high->commodity_4h` score `0.2205` n `46` status `ready` deltaP `10.7569` edge `-0.0103` maxDD `-0.3182`
- `market_context_high->crypto_alt_1h` score `-0.1999` n `65` status `ready` deltaP `9.4012` edge `-0.0148` maxDD `-3.5473`
- `market_context_high->fx_1h` score `-0.2687` n `65` status `ready` deltaP `2.4574` edge `-0.0044` maxDD `-0.3812`
- `market_context_high->index_4h` score `-0.6184` n `53` status `ready` deltaP `-1.1332` edge `0.0066` maxDD `-0.2659`
- `news_risk_high->fx_1h` score `-0.632` n `46` status `ready` deltaP `-6.372` edge `0.0001` maxDD `-0.0917`
- `market_context_high->metal_1h` score `-0.6909` n `65` status `ready` deltaP `-1.6674` edge `-0.0058` maxDD `-0.5858`
- `market_context_high->equity_4h` score `-0.8831` n `53` status `ready` deltaP `-3.4198` edge `0.0144` maxDD `-2.386`
- `market_context_high->index_1h` score `-1.4844` n `65` status `ready` deltaP `-10.0668` edge `-0.0068` maxDD `-0.3165`
- `news_risk_high->index_1h` score `-1.6069` n `46` status `ready` deltaP `-11.8394` edge `-0.0068` maxDD `-0.1878`
- `market_context_high->equity_1h` score `-1.6075` n `65` status `ready` deltaP `-3.2312` edge `-0.0545` maxDD `-1.967`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

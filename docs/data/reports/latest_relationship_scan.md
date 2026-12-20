# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T02:22:29.604092+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `80`

- Symbol pattern count: `8407`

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

- `news_risk_high->unknown_4h` score `772.3554` n `46` status `ready` deltaP `9.7893` edge `64.3049` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `221.5306` n `39` status `ready` deltaP `-2.8312` edge `18.4895` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `49.5355` n `46` status `ready` deltaP `8.5134` edge `4.0883` maxDD `-0.7014`
- `market_context_high->commodity_4h` score `1.3937` n `59` status `ready` deltaP `15.51` edge `0.0367` maxDD `-0.2499`
- `news_risk_high->commodity_24h` score `1.2971` n `39` status `ready` deltaP `29.18` edge `-0.002` maxDD `-0.4321`
- `news_risk_high->fx_4h` score `1.2649` n `46` status `ready` deltaP `20.2545` edge `0.005` maxDD `-0.1029`
- `news_risk_high->metal_1h` score `0.7555` n `46` status `ready` deltaP `12.8938` edge `0.0027` maxDD `-0.056`
- `market_context_high->commodity_1h` score `0.4576` n `71` status `ready` deltaP `7.6579` edge `0.0122` maxDD `-0.3427`
- `news_risk_high->metal_4h` score `0.3747` n `46` status `ready` deltaP `9.0403` edge `0.0093` maxDD `-0.0677`
- `news_risk_high->commodity_4h` score `0.2213` n `46` status `ready` deltaP `10.7569` edge `-0.0102` maxDD `-0.3182`
- `market_context_high->fx_4h` score `0.1939` n `59` status `ready` deltaP `10.7483` edge `0.0001` maxDD `-0.4183`
- `market_context_high->fx_1h` score `-0.3833` n `71` status `ready` deltaP `0.194` edge `-0.004` maxDD `-0.3812`
- `news_risk_high->fx_1h` score `-0.5923` n `46` status `ready` deltaP `-5.6235` edge `0.0002` maxDD `-0.0917`
- `market_context_high->index_4h` score `-0.8712` n `59` status `ready` deltaP `-5.5912` edge `0.0039` maxDD `-0.2659`
- `market_context_high->crypto_alt_1h` score `-0.909` n `71` status `ready` deltaP `6.1883` edge `-0.0435` maxDD `-3.5473`
- `market_context_high->metal_1h` score `-0.9614` n `71` status `ready` deltaP `-5.0793` edge `-0.0056` maxDD `-0.5858`
- `market_context_high->equity_4h` score `-1.2928` n `59` status `ready` deltaP `-7.8778` edge `-0.0084` maxDD `-2.386`
- `news_risk_high->index_1h` score `-1.5458` n `46` status `ready` deltaP `-11.0909` edge `-0.0067` maxDD `-0.1878`
- `market_context_high->index_1h` score `-1.6031` n `71` status `ready` deltaP `-11.5501` edge `-0.0068` maxDD `-0.3165`
- `market_context_high->equity_1h` score `-1.9573` n `71` status `ready` deltaP `-6.7534` edge `-0.056` maxDD `-1.967`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T01:22:28.545082+00:00`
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

- `news_risk_high->unknown_4h` score `772.2442` n `46` status `ready` deltaP `9.1795` edge `64.2997` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `221.8918` n `39` status `ready` deltaP `-2.8312` edge `18.5196` maxDD `-0.1125`
- `news_risk_high->unknown_1h` score `49.5714` n `46` status `ready` deltaP `8.8128` edge `4.0893` maxDD `-0.7014`
- `market_context_high->commodity_4h` score `1.3902` n `55` status `ready` deltaP `14.9861` edge `0.0399` maxDD `-0.2499`
- `news_risk_high->commodity_24h` score `1.2517` n `39` status `ready` deltaP `28.4856` edge `-0.0032` maxDD `-0.4321`
- `news_risk_high->fx_4h` score `1.2405` n `46` status `ready` deltaP `19.9496` edge `0.005` maxDD `-0.1029`
- `news_risk_high->metal_1h` score `0.7184` n `46` status `ready` deltaP `12.4447` edge `0.0026` maxDD `-0.056`
- `market_context_high->commodity_1h` score `0.6364` n `67` status `ready` deltaP `9.697` edge `0.0135` maxDD `-0.3427`
- `market_context_high->fx_4h` score `0.4224` n `55` status `ready` deltaP `15.1275` edge `0.0002` maxDD `-0.4183`
- `news_risk_high->metal_4h` score `0.3223` n `46` status `ready` deltaP `8.4306` edge `0.009` maxDD `-0.0677`
- `news_risk_high->commodity_4h` score `0.2205` n `46` status `ready` deltaP `10.7569` edge `-0.0103` maxDD `-0.3182`
- `market_context_high->fx_1h` score `-0.3335` n `67` status `ready` deltaP `1.1954` edge `-0.0043` maxDD `-0.3812`
- `market_context_high->crypto_alt_1h` score `-0.3663` n `67` status `ready` deltaP `8.953` edge `-0.0167` maxDD `-3.5473`
- `news_risk_high->fx_1h` score `-0.6164` n `46` status `ready` deltaP `-6.0726` edge `0.0001` maxDD `-0.0917`
- `market_context_high->index_4h` score `-0.7102` n `55` status `ready` deltaP `-2.7494` edge `0.0056` maxDD `-0.2659`
- `market_context_high->metal_1h` score `-0.7833` n `67` status `ready` deltaP `-2.8376` edge `-0.0057` maxDD `-0.5858`
- `market_context_high->equity_4h` score `-1.0311` n `55` status `ready` deltaP `-5.036` edge `0.0062` maxDD `-2.386`
- `market_context_high->index_1h` score `-1.5633` n `67` status `ready` deltaP `-11.0533` edge `-0.0068` maxDD `-0.3165`
- `news_risk_high->index_1h` score `-1.5818` n `46` status `ready` deltaP `-11.54` edge `-0.0067` maxDD `-0.1878`
- `market_context_high->equity_1h` score `-1.7109` n `67` status `ready` deltaP `-4.4932` edge `-0.0547` maxDD `-1.967`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

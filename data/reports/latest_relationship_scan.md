# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-01T06:07:29.005890+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11442`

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

- `news_risk_high->unknown_24h` score `523.1325` n `70` status `ready` deltaP `0.5208` edge `43.5909` maxDD `0.0`
- `risk_on_high->unknown_24h` score `487.0305` n `54` status `ready` deltaP `0.5208` edge `40.5824` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `487.0305` n `54` status `ready` deltaP `0.5208` edge `40.5824` maxDD `0.0`
- `market_context_high->unknown_24h` score `354.3813` n `235` status `ready` deltaP `0.5208` edge `29.5283` maxDD `0.0`
- `risk_on_high->unknown_4h` score `172.5912` n `54` status `ready` deltaP `5.6402` edge `14.345` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `172.5912` n `54` status `ready` deltaP `5.6402` edge `14.345` maxDD `0.0`
- `market_context_high->unknown_4h` score `103.2092` n `235` status `ready` deltaP `1.3849` edge `8.6088` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `94.3184` n `70` status `ready` deltaP `-8.1737` edge `7.9369` maxDD `-0.8035`
- `news_risk_high->unknown_4h` score `45.7299` n `70` status `ready` deltaP `2.7831` edge `3.8087` maxDD `-0.6475`
- `risk_on_high->unknown_1h` score `28.5406` n `54` status `ready` deltaP `-6.6922` edge `2.45` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `28.5406` n `54` status `ready` deltaP `-6.6922` edge `2.45` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `21.7298` n `235` status `ready` deltaP `1.188` edge `1.8299` maxDD `-1.1601`
- `risk_on_high->fx_24h` score `6.1181` n `54` status `ready` deltaP `61.4583` edge `0.1134` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.1181` n `54` status `ready` deltaP `61.4583` edge `0.1134` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.518` n `70` status `ready` deltaP `36.9693` edge `0.0878` maxDD `-0.2877`
- `news_risk_high->equity_24h` score `2.0353` n `70` status `ready` deltaP `22.9911` edge `0.2306` maxDD `-4.1681`
- `risk_on_high->fx_4h` score `1.3128` n `54` status `ready` deltaP `19.8453` edge `0.0132` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.3128` n `54` status `ready` deltaP `19.8453` edge `0.0132` maxDD `-0.2218`
- `news_risk_high->metal_1h` score `0.701` n `70` status `ready` deltaP `15.2652` edge `0.0117` maxDD `-0.221`
- `news_risk_high->metal_4h` score `0.5997` n `70` status `ready` deltaP `14.9695` edge `-0.0056` maxDD `-0.5375`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

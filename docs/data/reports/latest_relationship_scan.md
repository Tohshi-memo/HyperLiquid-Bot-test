# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-01T05:52:28.813609+00:00`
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

- `news_risk_high->unknown_24h` score `526.5501` n `71` status `ready` deltaP `0.5208` edge `43.8757` maxDD `0.0`
- `risk_on_high->unknown_24h` score `483.6717` n `54` status `ready` deltaP `0.5208` edge `40.3025` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `483.6717` n `54` status `ready` deltaP `0.5208` edge `40.3025` maxDD `0.0`
- `market_context_high->unknown_24h` score `351.0225` n `235` status `ready` deltaP `0.5208` edge `29.2484` maxDD `0.0`
- `risk_on_high->unknown_4h` score `171.582` n `54` status `ready` deltaP `5.6402` edge `14.2609` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `171.582` n `54` status `ready` deltaP `5.6402` edge `14.2609` maxDD `0.0`
- `market_context_high->unknown_4h` score `102.2` n `235` status `ready` deltaP `1.3849` edge `8.5247` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `91.7105` n `71` status `ready` deltaP `-8.0417` edge `7.7187` maxDD `-0.8035`
- `news_risk_high->unknown_4h` score `48.3887` n `71` status `ready` deltaP `2.8233` edge `4.03` maxDD `-0.6475`
- `risk_on_high->unknown_1h` score `28.4842` n `54` status `ready` deltaP `-6.8419` edge `2.4463` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `28.4842` n `54` status `ready` deltaP `-6.8419` edge `2.4463` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `21.6734` n `235` status `ready` deltaP `1.0383` edge `1.8262` maxDD `-1.1601`
- `risk_on_high->fx_24h` score `6.1181` n `54` status `ready` deltaP `61.4583` edge `0.1134` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.1181` n `54` status `ready` deltaP `61.4583` edge `0.1134` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.4958` n `71` status `ready` deltaP `36.9767` edge `0.0859` maxDD `-0.2877`
- `news_risk_high->equity_24h` score `1.838` n `71` status `ready` deltaP `21.985` edge `0.2209` maxDD `-4.5462`
- `risk_on_high->fx_4h` score `1.3006` n `54` status `ready` deltaP `19.6928` edge `0.0132` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.3006` n `54` status `ready` deltaP `19.6928` edge `0.0132` maxDD `-0.2218`
- `news_risk_high->metal_1h` score `0.7168` n `71` status `ready` deltaP `15.5984` edge `0.0115` maxDD `-0.221`
- `news_risk_high->metal_4h` score `0.6347` n `71` status `ready` deltaP `15.392` edge `-0.0055` maxDD `-0.5375`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

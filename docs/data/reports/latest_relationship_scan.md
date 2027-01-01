# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2027-01-01T06:22:35.208642+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11412`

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

- `news_risk_high->unknown_24h` score `542.5497` n `69` status `ready` deltaP `0.5208` edge `45.209` maxDD `0.0`
- `risk_on_high->unknown_24h` score `487.2441` n `54` status `ready` deltaP `0.5208` edge `40.6002` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `487.2441` n `54` status `ready` deltaP `0.5208` edge `40.6002` maxDD `0.0`
- `market_context_high->unknown_24h` score `354.5949` n `235` status `ready` deltaP `0.5208` edge `29.5461` maxDD `0.0`
- `risk_on_high->unknown_4h` score `172.806` n `54` status `ready` deltaP `5.6402` edge `14.3629` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `172.806` n `54` status `ready` deltaP `5.6402` edge `14.3629` maxDD `0.0`
- `market_context_high->unknown_4h` score `103.424` n `235` status `ready` deltaP `1.3849` edge `8.6267` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `96.748` n `69` status `ready` deltaP `-8.3139` edge `8.1403` maxDD `-0.8035`
- `news_risk_high->unknown_4h` score `49.2618` n `69` status `ready` deltaP `2.7416` edge `4.1033` maxDD `-0.6475`
- `risk_on_high->unknown_1h` score `28.6282` n `54` status `ready` deltaP `-6.5425` edge `2.4563` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `28.6282` n `54` status `ready` deltaP `-6.5425` edge `2.4563` maxDD `-1.1601`
- `market_context_high->unknown_1h` score `21.8174` n `235` status `ready` deltaP `1.3377` edge `1.8362` maxDD `-1.1601`
- `risk_on_high->fx_24h` score `6.1181` n `54` status `ready` deltaP `61.4583` edge `0.1134` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `6.1181` n `54` status `ready` deltaP `61.4583` edge `0.1134` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `3.5283` n `69` status `ready` deltaP `36.7829` edge `0.0899` maxDD `-0.2877`
- `news_risk_high->equity_24h` score `2.2264` n `69` status `ready` deltaP `24.0263` edge `0.2399` maxDD `-3.8377`
- `risk_on_high->fx_4h` score `1.314` n `54` status `ready` deltaP `19.8453` edge `0.0133` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.314` n `54` status `ready` deltaP `19.8453` edge `0.0133` maxDD `-0.2218`
- `news_risk_high->metal_1h` score `0.7536` n `69` status `ready` deltaP `16.2176` edge `0.0121` maxDD `-0.221`
- `news_risk_high->metal_4h` score `0.565` n `69` status `ready` deltaP `14.5347` edge `-0.0056` maxDD `-0.5375`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

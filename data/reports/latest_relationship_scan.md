# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T02:52:37.756747+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `10746`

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

- `news_risk_high->unknown_4h` score `718.1736` n `39` status `ready` deltaP `-0.2228` edge `59.8565` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `559.8172` n `52` status `ready` deltaP `3.125` edge `46.6306` maxDD `0.0`
- `market_context_high->unknown_4h` score `215.5331` n `57` status `ready` deltaP `5.7151` edge `17.9335` maxDD `-0.5073`
- `market_context_high->unknown_1h` score `71.9338` n `57` status `ready` deltaP `3.845` edge `5.9759` maxDD `-0.231`
- `market_context_high->equity_24h` score `15.7641` n `52` status `ready` deltaP `29.8611` edge `1.1146` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `14.4686` n `52` status `ready` deltaP `32.9193` edge `1.0123` maxDD `-0.7506`
- `market_context_high->crypto_major_24h` score `5.3069` n `52` status `ready` deltaP `13.1677` edge `0.6011` maxDD `-16.7312`
- `market_context_high->crypto_alt_4h` score `3.1827` n `57` status `ready` deltaP `13.765` edge `0.2599` maxDD `-3.5821`
- `market_context_high->metal_24h` score `2.7876` n `52` status `ready` deltaP `19.2174` edge `0.1512` maxDD `-1.0949`
- `market_context_high->crypto_major_4h` score `2.2335` n `57` status `ready` deltaP `8.2745` edge `0.4967` maxDD `-13.5743`
- `market_context_high->index_24h` score `2.1246` n `52` status `ready` deltaP `19.4979` edge `0.0858` maxDD `-0.432`
- `market_context_high->metal_4h` score `1.66` n `57` status `ready` deltaP `15.7521` edge `0.0581` maxDD `-0.3158`
- `news_risk_high->metal_4h` score `1.5703` n `39` status `ready` deltaP `20.8803` edge `0.0258` maxDD `-0.0649`
- `market_context_high->crypto_alt_1h` score `1.5167` n `57` status `ready` deltaP `12.7928` edge `0.0837` maxDD `-2.0741`
- `market_context_high->fx_4h` score `1.4221` n `57` status `ready` deltaP `19.7208` edge `0.0182` maxDD `-0.1598`
- `news_risk_high->commodity_4h` score `1.1906` n `39` status `ready` deltaP `19.0627` edge `0.0587` maxDD `-0.3182`
- `market_context_high->fx_24h` score `1.1056` n `52` status `ready` deltaP `23.4643` edge `0.0225` maxDD `-0.3081`
- `news_risk_high->fx_4h` score `0.8492` n `39` status `ready` deltaP `15.2674` edge `0.0036` maxDD `-0.1029`
- `market_context_high->crypto_major_1h` score `0.6832` n `57` status `ready` deltaP `3.8949` edge `0.1295` maxDD `-2.4297`
- `market_context_high->commodity_1h` score `0.4488` n `57` status `ready` deltaP `14.2242` edge `0.0023` maxDD `-1.4446`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

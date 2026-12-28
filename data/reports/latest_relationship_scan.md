# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-28T07:22:32.190977+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11995`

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

- `news_risk_high->unknown_24h` score `679.2258` n `74` status `ready` deltaP `2.2569` edge `56.5871` maxDD `0.0`
- `market_context_high->unknown_24h` score `541.1396` n `111` status `ready` deltaP `1.356` edge `45.0903` maxDD `-0.0166`
- `risk_on_high->unknown_4h` score `139.6139` n `58` status `ready` deltaP `10.2134` edge `11.5664` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `139.6139` n `58` status `ready` deltaP `10.2134` edge `11.5664` maxDD `0.0`
- `market_context_high->unknown_4h` score `70.1777` n `191` status `ready` deltaP `5.5014` edge `5.8204` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `1.2819` n `74` status `ready` deltaP `-4.406` edge `0.1638` maxDD `-1.2083`
- `news_risk_high->metal_4h` score `0.9962` n `74` status `ready` deltaP `18.1855` edge `0.005` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.7276` n `74` status `ready` deltaP `22.0392` edge `-0.0452` maxDD `-0.2877`
- `news_risk_high->fx_1h` score `0.5048` n `74` status `ready` deltaP `10.0623` edge `0.0008` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.4996` n `74` status `ready` deltaP `14.8442` edge `0.0006` maxDD `-0.3012`
- `news_risk_high->metal_1h` score `0.1492` n `74` status `ready` deltaP `6.4695` edge `-0.0004` maxDD `-0.221`
- `risk_on_high->fx_4h` score `0.0498` n `58` status `ready` deltaP `8.9728` edge `0.0` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.0498` n `58` status `ready` deltaP `8.9728` edge `0.0` maxDD `-0.2748`
- `market_context_high->index_1h` score `-0.19` n `203` status `ready` deltaP `7.0993` edge `-0.0001` maxDD `-0.7271`
- `risk_on_high->fx_1h` score `-0.2239` n `58` status `ready` deltaP `2.6998` edge `0.0007` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.2239` n `58` status `ready` deltaP `2.6998` edge `0.0007` maxDD `-0.1253`
- `news_risk_high->crypto_alt_1h` score `-0.2321` n `74` status `ready` deltaP `5.5511` edge `0.0318` maxDD `-3.8849`
- `news_risk_high->index_1h` score `-0.3317` n `74` status `ready` deltaP `-2.2536` edge `-0.0003` maxDD `-0.1763`
- `market_context_high->fx_1h` score `-0.3857` n `203` status `ready` deltaP `2.4535` edge `-0.0014` maxDD `-0.486`
- `market_context_high->index_24h` score `-0.4146` n `111` status `ready` deltaP `15.8831` edge `0.0122` maxDD `-2.6998`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

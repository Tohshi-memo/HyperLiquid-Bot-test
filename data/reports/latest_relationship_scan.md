# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-28T06:37:42.057584+00:00`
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

- `news_risk_high->unknown_24h` score `696.7668` n `74` status `ready` deltaP `2.4306` edge `58.0477` maxDD `0.0`
- `market_context_high->unknown_24h` score `500.7007` n `108` status `ready` deltaP `1.5047` edge `41.7194` maxDD `-0.0166`
- `risk_on_high->unknown_4h` score `139.7607` n `58` status `ready` deltaP `10.5183` edge `11.5766` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `139.7607` n `58` status `ready` deltaP `10.5183` edge `11.5766` maxDD `0.0`
- `market_context_high->unknown_4h` score `76.9281` n `188` status `ready` deltaP `5.7311` edge `6.3814` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `1.8867` n `74` status `ready` deltaP `-4.406` edge `0.2142` maxDD `-1.2083`
- `news_risk_high->metal_4h` score `1.0436` n `74` status `ready` deltaP `18.6429` edge `0.0059` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.7408` n `74` status `ready` deltaP `22.0392` edge `-0.0441` maxDD `-0.2877`
- `news_risk_high->fx_1h` score `0.5431` n `74` status `ready` deltaP `10.5114` edge `0.001` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.502` n `74` status `ready` deltaP `14.8442` edge `0.0008` maxDD `-0.3012`
- `news_risk_high->metal_1h` score `0.1492` n `74` status `ready` deltaP `6.4695` edge `-0.0004` maxDD `-0.221`
- `risk_on_high->fx_4h` score `0.0514` n `58` status `ready` deltaP `8.9728` edge `0.0002` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.0514` n `58` status `ready` deltaP `8.9728` edge `0.0002` maxDD `-0.2748`
- `market_context_high->index_24h` score `-0.1597` n `108` status `ready` deltaP `17.5347` edge `0.0163` maxDD `-2.2934`
- `market_context_high->index_1h` score `-0.178` n `200` status `ready` deltaP `7.2994` edge `0.0001` maxDD `-0.7271`
- `risk_on_high->fx_1h` score `-0.199` n `58` status `ready` deltaP `3.1489` edge `0.0009` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.199` n `58` status `ready` deltaP `3.1489` edge `0.0009` maxDD `-0.1253`
- `news_risk_high->crypto_alt_1h` score `-0.2407` n `74` status `ready` deltaP `5.5511` edge `0.0307` maxDD `-3.8849`
- `news_risk_high->index_1h` score `-0.3395` n `74` status `ready` deltaP `-2.4033` edge `-0.0003` maxDD `-0.1763`
- `market_context_high->fx_1h` score `-0.3997` n `200` status `ready` deltaP `2.2006` edge `-0.0015` maxDD `-0.486`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

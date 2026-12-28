# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-28T13:52:31.808122+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12360`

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

- `market_context_high->unknown_24h` score `622.8578` n `137` status `ready` deltaP `1.0032` edge `51.9025` maxDD `-0.0166`
- `news_risk_high->unknown_24h` score `580.0674` n `74` status `ready` deltaP `1.7331` edge `48.3274` maxDD `0.0`
- `risk_on_high->unknown_4h` score `111.0965` n `58` status `ready` deltaP `9.7561` edge `9.193` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `111.0965` n `58` status `ready` deltaP `9.7561` edge `9.193` maxDD `0.0`
- `market_context_high->unknown_4h` score `88.7668` n `216` status `ready` deltaP `5.5894` edge `7.3689` maxDD `-0.3812`
- `news_risk_high->metal_4h` score `0.9672` n `74` status `ready` deltaP `18.0331` edge `0.0036` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.7055` n `74` status `ready` deltaP `22.1532` edge `-0.0478` maxDD `-0.2877`
- `news_risk_high->fx_1h` score `0.5419` n `74` status `ready` deltaP `10.5114` edge `0.0009` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.507` n `74` status `ready` deltaP `14.9967` edge `0.0002` maxDD `-0.3012`
- `news_risk_high->metal_1h` score `0.1407` n `74` status `ready` deltaP `6.3198` edge `-0.0005` maxDD `-0.221`
- `news_risk_high->commodity_24h` score `0.0549` n `74` status `ready` deltaP `13.1575` edge `0.1476` maxDD `-3.596`
- `risk_on_high->fx_4h` score `0.0546` n `58` status `ready` deltaP `9.1253` edge `-0.0004` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.0546` n `58` status `ready` deltaP `9.1253` edge `-0.0004` maxDD `-0.2748`
- `market_context_high->fx_24h` score `0.0057` n `137` status `ready` deltaP `12.5606` edge `0.0215` maxDD `-1.0474`
- `risk_on_high->fx_1h` score `-0.1997` n `58` status `ready` deltaP `3.1489` edge `0.0008` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.1997` n `58` status `ready` deltaP `3.1489` edge `0.0008` maxDD `-0.1253`
- `market_context_high->index_1h` score `-0.224` n `228` status `ready` deltaP `6.7181` edge `-0.0002` maxDD `-0.8642`
- `market_context_high->fx_1h` score `-0.3158` n `228` status `ready` deltaP `3.648` edge `-0.0004` maxDD `-0.486`
- `news_risk_high->index_1h` score `-0.373` n `74` status `ready` deltaP `-3.0021` edge `-0.0006` maxDD `-0.1763`
- `news_risk_high->crypto_alt_1h` score `-0.3926` n `74` status `ready` deltaP `3.7547` edge `0.0232` maxDD `-3.8849`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

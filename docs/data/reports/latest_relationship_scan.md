# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T22:26:34.734182+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12086`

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

- `news_risk_high->unknown_24h` score `1016.1328` n `34` status `ready` deltaP `7.6256` edge `84.6269` maxDD `0.0`
- `news_risk_high->unknown_1h` score `19.5841` n `74` status `ready` deltaP `-3.2084` edge `1.681` maxDD `-1.2083`
- `news_risk_high->commodity_24h` score `4.2334` n `34` status `ready` deltaP `40.9216` edge `0.1038` maxDD `-0.5727`
- `market_context_high->equity_24h` score `3.9888` n `103` status `ready` deltaP `20.8915` edge `0.4974` maxDD `-17.009`
- `news_risk_high->metal_24h` score `2.7124` n `34` status `ready` deltaP `37.9651` edge `-0.0178` maxDD `-0.0748`
- `news_risk_high->fx_24h` score `2.5867` n `34` status `ready` deltaP `32.7862` edge `0.0223` maxDD `-0.0254`
- `market_context_high->index_24h` score `1.8432` n `103` status `ready` deltaP `25.8821` edge `0.0424` maxDD `-1.2412`
- `market_context_high->metal_24h` score `1.3524` n `103` status `ready` deltaP `17.6339` edge `0.0946` maxDD `-3.6233`
- `news_risk_high->metal_4h` score `1.2899` n `74` status `ready` deltaP `22.6063` edge `0.0` maxDD `-0.4576`
- `news_risk_high->fx_4h` score `0.7745` n `74` status `ready` deltaP `17.7406` edge `0.0042` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6377` n `74` status `ready` deltaP `11.5593` edge `0.0019` maxDD `-0.0655`
- `news_risk_high->metal_1h` score `0.2216` n `74` status `ready` deltaP `8.1162` edge `-0.0021` maxDD `-0.221`
- `news_risk_high->crypto_alt_1h` score `-0.2072` n `74` status `ready` deltaP `6.0002` edge `0.032` maxDD `-3.8849`
- `news_risk_high->index_1h` score `-0.2702` n `74` status `ready` deltaP `-0.9063` edge `-0.0014` maxDD `-0.1763`
- `market_context_high->index_1h` score `-0.3116` n `125` status `ready` deltaP `4.5964` edge `0.0011` maxDD `-0.7348`
- `market_context_high->metal_1h` score `-0.3889` n `125` status `ready` deltaP `3.3054` edge `0.0068` maxDD `-0.9622`
- `news_risk_high->crypto_major_1h` score `-0.5982` n `74` status `ready` deltaP `2.8565` edge `-0.0007` maxDD `-5.2699`
- `market_context_high->index_4h` score `-0.6259` n `114` status `ready` deltaP `0.1524` edge `0.0117` maxDD `-0.7699`
- `market_context_high->commodity_4h` score `-0.7198` n `114` status `ready` deltaP `6.5147` edge `-0.0048` maxDD `-2.8067`
- `news_risk_high->crypto_alt_4h` score `-0.7953` n `74` status `ready` deltaP `13.2498` edge `0.0475` maxDD `-13.0232`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

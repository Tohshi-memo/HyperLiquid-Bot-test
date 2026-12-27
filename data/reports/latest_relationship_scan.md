# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T00:07:30.385939+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12070`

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

- `news_risk_high->unknown_24h` score `986.1577` n `41` status `ready` deltaP `6.5858` edge `82.1359` maxDD `0.0`
- `news_risk_high->unknown_1h` score `19.6573` n `74` status `ready` deltaP `-3.2084` edge `1.6871` maxDD `-1.2083`
- `market_context_high->equity_24h` score `5.382` n `96` status `ready` deltaP `24.9169` edge `0.5575` maxDD `-17.009`
- `news_risk_high->fx_24h` score `2.5542` n `41` status `ready` deltaP `32.3202` edge `0.0227` maxDD `-0.0254`
- `market_context_high->index_24h` score `2.3062` n `96` status `ready` deltaP `30.9792` edge `0.047` maxDD `-1.2412`
- `market_context_high->metal_24h` score `1.928` n `96` status `ready` deltaP `23.0142` edge `0.1067` maxDD `-3.6233`
- `news_risk_high->commodity_24h` score `1.5152` n `41` status `ready` deltaP `26.0303` edge `0.0816` maxDD `-1.2038`
- `news_risk_high->metal_4h` score `1.2777` n `74` status `ready` deltaP `22.4538` edge `0.0` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.9153` n `41` status `ready` deltaP `21.8963` edge `-0.0286` maxDD `-0.2877`
- `news_risk_high->fx_4h` score `0.7623` n `74` status `ready` deltaP `17.5882` edge `0.0042` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6257` n `74` status `ready` deltaP `11.4096` edge `0.0019` maxDD `-0.0655`
- `news_risk_high->metal_1h` score `0.2216` n `74` status `ready` deltaP `8.1162` edge `-0.0021` maxDD `-0.221`
- `market_context_high->index_1h` score `-0.2086` n `125` status `ready` deltaP `6.5473` edge `0.0012` maxDD `-0.7271`
- `news_risk_high->crypto_alt_1h` score `-0.2173` n `74` status `ready` deltaP `5.8505` edge `0.0317` maxDD `-3.8849`
- `market_context_high->index_4h` score `-0.2528` n `113` status `ready` deltaP `3.3725` edge `0.0126` maxDD `-0.7333`
- `news_risk_high->index_1h` score `-0.2936` n `74` status `ready` deltaP `-1.3554` edge `-0.0014` maxDD `-0.1763`
- `market_context_high->metal_1h` score `-0.3897` n `125` status `ready` deltaP `3.3054` edge `0.0067` maxDD `-0.9622`
- `news_risk_high->crypto_major_1h` score `-0.5936` n `74` status `ready` deltaP `3.0062` edge `-0.0011` maxDD `-5.2699`
- `market_context_high->commodity_4h` score `-0.7654` n `113` status `ready` deltaP `4.0039` edge `-0.0064` maxDD `-2.8067`
- `news_risk_high->crypto_alt_4h` score `-0.8185` n `74` status `ready` deltaP `13.4023` edge `0.0435` maxDD `-13.0232`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

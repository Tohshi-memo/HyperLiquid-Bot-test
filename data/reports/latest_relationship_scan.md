# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T07:37:31.453236+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11557`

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

- `news_risk_high->unknown_24h` score `946.8473` n `56` status `ready` deltaP `6.7708` edge `78.8588` maxDD `0.0`
- `market_context_high->unknown_4h` score `42.4253` n `113` status `ready` deltaP `3.9256` edge `3.5182` maxDD `-0.3812`
- `market_context_high->equity_24h` score `8.3436` n `66` status `ready` deltaP `34.7064` edge `0.7057` maxDD `-17.009`
- `news_risk_high->unknown_1h` score `4.3814` n `74` status `ready` deltaP `-4.1066` edge `0.4201` maxDD `-1.2083`
- `market_context_high->index_24h` score `3.2892` n `66` status `ready` deltaP `38.7626` edge `0.0562` maxDD `-1.2412`
- `news_risk_high->metal_24h` score `1.4998` n `56` status `ready` deltaP `27.8522` edge `-0.0196` maxDD `-0.2877`
- `market_context_high->equity_4h` score `1.1646` n `113` status `ready` deltaP `15.7066` edge `0.1297` maxDD `-7.3219`
- `news_risk_high->metal_4h` score `1.0791` n `74` status `ready` deltaP `20.1672` edge `-0.0013` maxDD `-0.4576`
- `market_context_high->metal_24h` score `0.778` n `66` status `ready` deltaP `13.6206` edge `0.1084` maxDD `-3.6233`
- `news_risk_high->fx_4h` score `0.7537` n `74` status `ready` deltaP `17.4357` edge `0.0045` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6138` n `74` status `ready` deltaP `11.2599` edge `0.0019` maxDD `-0.0655`
- `market_context_high->metal_1h` score `0.4557` n `125` status `ready` deltaP `13.7102` edge `0.0086` maxDD `-0.9622`
- `market_context_high->metal_4h` score `0.449` n `113` status `ready` deltaP `12.1667` edge `0.0188` maxDD `-2.3332`
- `market_context_high->index_1h` score `0.1025` n `125` status `ready` deltaP `11.7497` edge `0.0018` maxDD `-0.7271`
- `news_risk_high->fx_24h` score `0.0973` n `56` status `ready` deltaP `10.0199` edge `0.0113` maxDD `-0.266`
- `news_risk_high->metal_1h` score `0.0939` n `74` status `ready` deltaP `5.721` edge `-0.0025` maxDD `-0.221`
- `news_risk_high->commodity_24h` score `-0.1872` n `56` status `ready` deltaP `9.127` edge `0.0557` maxDD `-2.5774`
- `market_context_high->index_4h` score `-0.2174` n `113` status `ready` deltaP `2.64` edge `0.0137` maxDD `-0.7333`
- `news_risk_high->crypto_alt_1h` score `-0.2929` n `74` status `ready` deltaP `5.2517` edge `0.026` maxDD `-3.8849`
- `news_risk_high->index_1h` score `-0.3566` n `74` status `ready` deltaP `-2.553` edge `-0.0015` maxDD `-0.1763`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

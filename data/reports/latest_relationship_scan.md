# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T09:07:36.827191+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11528`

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

- `news_risk_high->unknown_24h` score `976.9349` n `62` status `ready` deltaP `6.7708` edge `81.3661` maxDD `0.0`
- `market_context_high->unknown_4h` score `55.0469` n `113` status `ready` deltaP `3.9256` edge `4.57` maxDD `-0.3812`
- `market_context_high->equity_24h` score `7.9527` n `60` status `ready` deltaP `33.6458` edge `0.6802` maxDD `-17.009`
- `news_risk_high->unknown_1h` score `4.3634` n `74` status `ready` deltaP `-4.1066` edge `0.4186` maxDD `-1.2083`
- `market_context_high->index_24h` score `3.1018` n `60` status `ready` deltaP `36.9444` edge `0.0527` maxDD `-1.2412`
- `market_context_high->equity_4h` score `2.0365` n `113` status `ready` deltaP `20.1017` edge `0.144` maxDD `-5.9976`
- `news_risk_high->metal_24h` score `1.6614` n `62` status `ready` deltaP `29.4075` edge `-0.0165` maxDD `-0.2877`
- `market_context_high->crypto_alt_24h` score `1.1783` n `60` status `ready` deltaP `18.4375` edge `0.5736` maxDD `-37.9697`
- `market_context_high->crypto_major_24h` score `1.0794` n `60` status `ready` deltaP `8.993` edge `0.4697` maxDD `-25.6351`
- `news_risk_high->metal_4h` score `1.0767` n `74` status `ready` deltaP `20.1672` edge `-0.0015` maxDD `-0.4576`
- `news_risk_high->fx_4h` score `0.7513` n `74` status `ready` deltaP `17.4357` edge `0.0043` maxDD `-0.3012`
- `market_context_high->metal_24h` score `0.6914` n `60` status `ready` deltaP `10.5903` edge `0.1175` maxDD `-3.6233`
- `news_risk_high->fx_1h` score `0.6389` n `74` status `ready` deltaP `11.5593` edge `0.002` maxDD `-0.0655`
- `market_context_high->metal_1h` score `0.5101` n `125` status `ready` deltaP `14.3605` edge `0.0088` maxDD `-0.9622`
- `market_context_high->metal_4h` score `0.4574` n `113` status `ready` deltaP `12.1667` edge `0.0195` maxDD `-2.3332`
- `market_context_high->index_4h` score `0.178` n `113` status `ready` deltaP `7.0351` edge `0.0146` maxDD `-0.7333`
- `news_risk_high->metal_1h` score `0.0862` n `74` status `ready` deltaP `5.5713` edge `-0.0025` maxDD `-0.221`
- `market_context_high->index_1h` score `0.0493` n `125` status `ready` deltaP `11.0994` edge `0.0017` maxDD `-0.7271`
- `market_context_high->fx_24h` score `-0.2759` n `60` status `ready` deltaP `7.6389` edge `-0.0026` maxDD `-2.0296`
- `news_risk_high->crypto_alt_1h` score `-0.2968` n `74` status `ready` deltaP `5.2517` edge `0.0255` maxDD `-3.8849`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

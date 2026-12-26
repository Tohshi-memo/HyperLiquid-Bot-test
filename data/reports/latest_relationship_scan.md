# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T20:37:34.094331+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12344`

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

- `news_risk_high->unknown_24h` score `1033.1372` n `32` status `ready` deltaP `8.6655` edge `86.037` maxDD `0.0`
- `news_risk_high->unknown_1h` score `20.8765` n `74` status `ready` deltaP `-3.2084` edge `1.7887` maxDD `-1.2083`
- `news_risk_high->commodity_24h` score `4.858` n `32` status `ready` deltaP `45.5698` edge `0.1133` maxDD `-0.3143`
- `news_risk_high->metal_24h` score `3.2867` n `32` status `ready` deltaP `43.1542` edge `-0.0138` maxDD `0.0`
- `market_context_high->equity_24h` score `2.8569` n `110` status `ready` deltaP `17.0127` edge `0.4581` maxDD `-17.009`
- `news_risk_high->fx_24h` score `2.5154` n `32` status `ready` deltaP `32.0299` edge `0.0214` maxDD `-0.0254`
- `market_context_high->index_24h` score `1.5162` n `110` status `ready` deltaP `22.1695` edge `0.0399` maxDD `-1.2412`
- `news_risk_high->metal_4h` score `1.2521` n `74` status `ready` deltaP `22.149` edge `-0.0001` maxDD `-0.4576`
- `market_context_high->metal_24h` score `1.097` n `110` status `ready` deltaP `15.8815` edge `0.085` maxDD `-3.6233`
- `news_risk_high->fx_4h` score `0.6989` n `74` status `ready` deltaP `16.826` edge `0.004` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6018` n `74` status `ready` deltaP `11.1102` edge `0.0019` maxDD `-0.0655`
- `news_risk_high->metal_1h` score `0.206` n `74` status `ready` deltaP `7.8168` edge `-0.0021` maxDD `-0.221`
- `market_context_high->index_1h` score `-0.1749` n `125` status `ready` deltaP `7.1976` edge `0.0013` maxDD `-0.7365`
- `news_risk_high->crypto_alt_1h` score `-0.2944` n `74` status `ready` deltaP `5.2517` edge `0.0258` maxDD `-3.8849`
- `news_risk_high->index_1h` score `-0.3022` n `74` status `ready` deltaP `-1.5051` edge `-0.0015` maxDD `-0.1763`
- `market_context_high->metal_1h` score `-0.4919` n `125` status `ready` deltaP `4.606` edge `0.007` maxDD `-0.9622`
- `market_context_high->commodity_4h` score `-0.5972` n `119` status `ready` deltaP `8.5737` edge `-0.0028` maxDD `-2.8067`
- `news_risk_high->crypto_major_1h` score `-0.6863` n `74` status `ready` deltaP `1.9583` edge `-0.006` maxDD `-5.2699`
- `market_context_high->index_4h` score `-0.7343` n `119` status `ready` deltaP `0.0371` edge `0.0113` maxDD `-0.7887`
- `market_context_high->fx_1h` score `-0.8485` n `125` status `ready` deltaP `-2.5006` edge `-0.0029` maxDD `-0.4246`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

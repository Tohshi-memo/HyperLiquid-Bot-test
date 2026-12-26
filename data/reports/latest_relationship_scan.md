# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T21:52:30.052511+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12110`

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

- `news_risk_high->unknown_24h` score `1021.3662` n `32` status `ready` deltaP `7.9723` edge `85.0607` maxDD `0.0`
- `news_risk_high->unknown_1h` score `21.1921` n `74` status `ready` deltaP `-3.0587` edge `1.814` maxDD `-1.2083`
- `news_risk_high->commodity_24h` score `4.9267` n `32` status `ready` deltaP `46.263` edge `0.1144` maxDD `-0.3143`
- `market_context_high->equity_24h` score `3.6348` n `105` status `ready` deltaP `19.6963` edge `0.4842` maxDD `-17.009`
- `news_risk_high->metal_24h` score `3.3458` n `32` status `ready` deltaP `43.8475` edge `-0.0135` maxDD `0.0`
- `news_risk_high->fx_24h` score `2.5118` n `32` status `ready` deltaP `32.0299` edge `0.0211` maxDD `-0.0254`
- `market_context_high->index_24h` score `1.7271` n `105` status `ready` deltaP `24.5506` edge `0.0416` maxDD `-1.2412`
- `news_risk_high->metal_4h` score `1.2899` n `74` status `ready` deltaP `22.6063` edge `0.0` maxDD `-0.4576`
- `market_context_high->metal_24h` score `1.204` n `105` status `ready` deltaP `16.2285` edge `0.0916` maxDD `-3.6233`
- `news_risk_high->fx_4h` score `0.7623` n `74` status `ready` deltaP `17.5882` edge `0.0042` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6389` n `74` status `ready` deltaP `11.5593` edge `0.002` maxDD `-0.0655`
- `news_risk_high->metal_1h` score `0.2216` n `74` status `ready` deltaP `8.1162` edge `-0.0021` maxDD `-0.221`
- `news_risk_high->crypto_alt_1h` score `-0.229` n `74` status `ready` deltaP `5.8505` edge `0.0302` maxDD `-3.8849`
- `news_risk_high->index_1h` score `-0.2702` n `74` status `ready` deltaP `-0.9063` edge `-0.0014` maxDD `-0.1763`
- `market_context_high->index_1h` score `-0.3117` n `125` status `ready` deltaP `4.5964` edge `0.0011` maxDD `-0.7365`
- `market_context_high->metal_1h` score `-0.5983` n `125` status `ready` deltaP `3.3054` edge `0.0068` maxDD `-0.9622`
- `news_risk_high->crypto_major_1h` score `-0.6263` n `74` status `ready` deltaP `2.5571` edge `-0.0023` maxDD `-5.2699`
- `market_context_high->commodity_4h` score `-0.7008` n `115` status `ready` deltaP `6.82` edge `-0.0044` maxDD `-2.8067`
- `market_context_high->index_4h` score `-0.745` n `115` status `ready` deltaP `-0.847` edge `0.0116` maxDD `-0.7836`
- `news_risk_high->crypto_alt_4h` score `-0.8306` n `74` status `ready` deltaP `12.9449` edge `0.045` maxDD `-13.0232`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

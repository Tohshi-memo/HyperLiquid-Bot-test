# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T23:22:48.941752+00:00`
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

- `news_risk_high->unknown_24h` score `1001.0937` n `38` status `ready` deltaP `7.1057` edge `83.3771` maxDD `0.0`
- `news_risk_high->unknown_1h` score `19.6873` n `74` status `ready` deltaP `-3.0587` edge `1.6886` maxDD `-1.2083`
- `market_context_high->equity_24h` score `4.7423` n `99` status `ready` deltaP `23.1011` edge `0.5288` maxDD `-17.009`
- `news_risk_high->fx_24h` score `2.6894` n `38` status `ready` deltaP `33.9505` edge `0.0231` maxDD `-0.0254`
- `market_context_high->index_24h` score `2.0979` n `99` status `ready` deltaP `28.7065` edge `0.0448` maxDD `-1.2412`
- `news_risk_high->commodity_24h` score `2.016` n `38` status `ready` deltaP `31.807` edge `0.091` maxDD `-0.8997`
- `market_context_high->metal_24h` score `1.6713` n `99` status `ready` deltaP `20.6152` edge `0.1013` maxDD `-3.6233`
- `news_risk_high->metal_24h` score `1.6224` n `38` status `ready` deltaP `28.058` edge `-0.0244` maxDD `-0.1961`
- `news_risk_high->metal_4h` score `1.2899` n `74` status `ready` deltaP `22.6063` edge `0.0` maxDD `-0.4576`
- `news_risk_high->fx_4h` score `0.7745` n `74` status `ready` deltaP `17.7406` edge `0.0042` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6257` n `74` status `ready` deltaP `11.4096` edge `0.0019` maxDD `-0.0655`
- `news_risk_high->metal_1h` score `0.2216` n `74` status `ready` deltaP `8.1162` edge `-0.0021` maxDD `-0.221`
- `news_risk_high->crypto_alt_1h` score `-0.1916` n `74` status `ready` deltaP `6.1499` edge `0.033` maxDD `-3.8849`
- `market_context_high->index_1h` score `-0.2086` n `125` status `ready` deltaP `6.5473` edge `0.0012` maxDD `-0.7271`
- `news_risk_high->index_1h` score `-0.2936` n `74` status `ready` deltaP `-1.3554` edge `-0.0014` maxDD `-0.1763`
- `market_context_high->index_4h` score `-0.3591` n `113` status `ready` deltaP `2.64` edge `0.0122` maxDD `-0.7333`
- `market_context_high->metal_1h` score `-0.3889` n `125` status `ready` deltaP `3.3054` edge `0.0068` maxDD `-0.9622`
- `news_risk_high->crypto_major_1h` score `-0.5788` n `74` status `ready` deltaP `3.1559` edge `-0.0002` maxDD `-5.2699`
- `news_risk_high->crypto_alt_4h` score `-0.7866` n `74` status `ready` deltaP `13.4023` edge `0.0476` maxDD `-13.0232`
- `market_context_high->commodity_4h` score `-0.8559` n `113` status `ready` deltaP `4.0039` edge `-0.0055` maxDD `-2.8067`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T22:52:29.051953+00:00`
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

- `news_risk_high->unknown_24h` score `1010.5906` n `36` status `ready` deltaP `7.4523` edge `84.1662` maxDD `0.0`
- `news_risk_high->unknown_1h` score `19.6405` n `74` status `ready` deltaP `-3.2084` edge `1.6857` maxDD `-1.2083`
- `market_context_high->equity_24h` score `4.3609` n `101` status `ready` deltaP `21.9675` edge `0.5129` maxDD `-17.009`
- `news_risk_high->fx_24h` score `2.647` n `36` status `ready` deltaP `33.42` edge `0.0231` maxDD `-0.0254`
- `news_risk_high->commodity_24h` score `2.3514` n `36` status `ready` deltaP `36.0196` edge `0.096` maxDD `-0.7736`
- `news_risk_high->metal_24h` score `2.143` n `36` status `ready` deltaP `32.7364` edge `-0.0213` maxDD `-0.1351`
- `market_context_high->index_24h` score `1.9683` n `101` status `ready` deltaP `27.2663` edge `0.0436` maxDD `-1.2412`
- `market_context_high->metal_24h` score `1.5089` n `101` status `ready` deltaP `19.095` edge `0.0979` maxDD `-3.6233`
- `news_risk_high->metal_4h` score `1.2899` n `74` status `ready` deltaP `22.6063` edge `0.0` maxDD `-0.4576`
- `news_risk_high->fx_4h` score `0.7745` n `74` status `ready` deltaP `17.7406` edge `0.0042` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6257` n `74` status `ready` deltaP `11.4096` edge `0.0019` maxDD `-0.0655`
- `news_risk_high->metal_1h` score `0.2216` n `74` status `ready` deltaP `8.1162` edge `-0.0021` maxDD `-0.221`
- `news_risk_high->crypto_alt_1h` score `-0.1994` n `74` status `ready` deltaP `6.0002` edge `0.033` maxDD `-3.8849`
- `market_context_high->index_1h` score `-0.2424` n `125` status `ready` deltaP `5.897` edge `0.0012` maxDD `-0.7273`
- `news_risk_high->index_1h` score `-0.2858` n `74` status `ready` deltaP `-1.2057` edge `-0.0014` maxDD `-0.1763`
- `market_context_high->metal_1h` score `-0.3897` n `125` status `ready` deltaP `3.3054` edge `0.0067` maxDD `-0.9622`
- `market_context_high->index_4h` score `-0.5031` n `113` status `ready` deltaP `1.175` edge `0.012` maxDD `-0.7467`
- `news_risk_high->crypto_major_1h` score `-0.578` n `74` status `ready` deltaP `3.1559` edge `-0.0001` maxDD `-5.2699`
- `news_risk_high->crypto_alt_4h` score `-0.7669` n `74` status `ready` deltaP `13.5547` edge `0.0491` maxDD `-13.0232`
- `market_context_high->commodity_4h` score `-0.7781` n `113` status `ready` deltaP `5.4689` edge `-0.0053` maxDD `-2.8067`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

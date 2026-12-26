# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T04:22:29.626403+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `11918`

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

- `news_risk_high->unknown_1h` score `3.9074` n `58` status `ready` deltaP `0.2736` edge `0.3514` maxDD `-1.2083`
- `news_risk_high->crypto_alt_4h` score `2.8887` n `49` status `ready` deltaP `19.3878` edge `0.1839` maxDD `-3.461`
- `news_risk_high->fx_1h` score `1.1965` n `58` status `ready` deltaP `18.439` edge `0.0026` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.822` n `49` status `ready` deltaP `23.9267` edge `0.0038` maxDD `-0.3012`
- `news_risk_high->crypto_alt_1h` score `0.7569` n `58` status `ready` deltaP `8.6207` edge `0.0576` maxDD `-1.4929`
- `news_risk_high->metal_4h` score `0.6283` n `49` status `ready` deltaP `14.2981` edge `-0.0012` maxDD `-0.3411`
- `market_context_high->metal_24h` score `0.2527` n `139` status `ready` deltaP `10.7178` edge `0.0574` maxDD `-3.6233`
- `news_risk_high->commodity_4h` score `0.1989` n `49` status `ready` deltaP `8.7948` edge `0.0145` maxDD `-0.8582`
- `news_risk_high->metal_1h` score `0.1171` n `58` status `ready` deltaP `6.2255` edge `-0.0029` maxDD `-0.221`
- `market_context_high->metal_1h` score `-0.3003` n `139` status `ready` deltaP `5.1588` edge `0.0058` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.4281` n `139` status `ready` deltaP `2.4846` edge `0.0009` maxDD `-0.7879`
- `market_context_high->index_24h` score `-0.4291` n `139` status `ready` deltaP `10.2303` edge `0.0289` maxDD `-1.5022`
- `market_context_high->fx_1h` score `-0.5143` n `139` status `ready` deltaP `1.5573` edge `-0.0021` maxDD `-0.4246`
- `market_context_high->commodity_4h` score `-0.5756` n `139` status `ready` deltaP `8.8535` edge `-0.0019` maxDD `-2.8067`
- `news_risk_high->crypto_major_4h` score `-0.8366` n `49` status `ready` deltaP `11.8` edge `0.0307` maxDD `-12.3302`
- `market_context_high->index_4h` score `-0.8895` n `139` status `ready` deltaP `-2.2559` edge `0.0087` maxDD `-0.9491`
- `news_risk_high->crypto_major_1h` score `-0.9628` n `58` status `ready` deltaP `0.2271` edge `-0.0283` maxDD `-5.0651`
- `market_context_high->metal_4h` score `-0.9639` n `139` status `ready` deltaP `0.1886` edge `0.0085` maxDD `-2.3332`
- `market_context_high->commodity_1h` score `-1.0372` n `139` status `ready` deltaP `-2.4642` edge `-0.01` maxDD `-2.19`
- `news_risk_high->index_1h` score `-1.2399` n `58` status `ready` deltaP `-10.9488` edge `-0.0028` maxDD `-0.2026`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

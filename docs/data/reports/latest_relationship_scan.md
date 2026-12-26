# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T04:07:34.619639+00:00`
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

- `news_risk_high->unknown_1h` score `3.9794` n `58` status `ready` deltaP `0.4233` edge `0.3564` maxDD `-1.2083`
- `news_risk_high->crypto_alt_4h` score `3.2393` n `48` status `ready` deltaP `20.6809` edge `0.2045` maxDD `-3.461`
- `news_risk_high->fx_1h` score `1.2097` n `58` status `ready` deltaP `18.5887` edge `0.0027` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.7996` n `48` status `ready` deltaP `23.5265` edge `0.0036` maxDD `-0.3012`
- `news_risk_high->crypto_alt_1h` score `0.7257` n `58` status `ready` deltaP `8.471` edge `0.056` maxDD `-1.4929`
- `news_risk_high->metal_4h` score `0.5873` n `48` status `ready` deltaP `13.7704` edge `-0.0011` maxDD `-0.3411`
- `news_risk_high->commodity_4h` score `0.3646` n `48` status `ready` deltaP `9.8577` edge `0.0162` maxDD `-0.7894`
- `market_context_high->metal_24h` score `0.269` n `139` status `ready` deltaP `10.8911` edge `0.0576` maxDD `-3.6233`
- `news_risk_high->metal_1h` score `0.1093` n `58` status `ready` deltaP `6.0758` edge `-0.0029` maxDD `-0.221`
- `news_risk_high->crypto_major_4h` score `-0.2932` n `48` status `ready` deltaP `13.0082` edge `0.0659` maxDD `-10.5506`
- `market_context_high->metal_1h` score `-0.3081` n `139` status `ready` deltaP `5.0091` edge `0.0058` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.4281` n `139` status `ready` deltaP `2.4846` edge `0.0009` maxDD `-0.7879`
- `market_context_high->index_24h` score `-0.4298` n `139` status `ready` deltaP `10.2303` edge `0.0288` maxDD `-1.5022`
- `market_context_high->fx_1h` score `-0.5011` n `139` status `ready` deltaP `1.707` edge `-0.002` maxDD `-0.4246`
- `market_context_high->commodity_4h` score `-0.5748` n `139` status `ready` deltaP `8.8535` edge `-0.0018` maxDD `-2.8067`
- `market_context_high->index_4h` score `-0.8974` n `139` status `ready` deltaP `-2.4084` edge `0.0087` maxDD `-0.9491`
- `market_context_high->metal_4h` score `-0.9559` n `139` status `ready` deltaP `0.3411` edge `0.0085` maxDD `-2.3332`
- `news_risk_high->crypto_major_1h` score `-0.9885` n `58` status `ready` deltaP `0.0774` edge `-0.0306` maxDD `-5.0651`
- `market_context_high->commodity_1h` score `-1.0286` n `139` status `ready` deltaP `-2.3145` edge `-0.0099` maxDD `-2.19`
- `news_risk_high->index_1h` score `-1.2399` n `58` status `ready` deltaP `-10.9488` edge `-0.0028` maxDD `-0.2026`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

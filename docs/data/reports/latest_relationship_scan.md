# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T04:37:36.632519+00:00`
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

- `news_risk_high->unknown_1h` score `3.8774` n `58` status `ready` deltaP `0.2736` edge `0.3489` maxDD `-1.2083`
- `news_risk_high->crypto_alt_4h` score `2.5338` n `50` status `ready` deltaP `18.1524` edge `0.1664` maxDD `-3.7681`
- `news_risk_high->fx_1h` score `1.1965` n `58` status `ready` deltaP `18.439` edge `0.0026` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.8424` n `50` status `ready` deltaP `24.3049` edge `0.0039` maxDD `-0.3012`
- `news_risk_high->crypto_alt_1h` score `0.7821` n `58` status `ready` deltaP `8.7704` edge `0.0587` maxDD `-1.4929`
- `news_risk_high->metal_4h` score `0.5299` n `50` status `ready` deltaP `13.1037` edge `-0.0014` maxDD `-0.3441`
- `market_context_high->metal_24h` score `0.2445` n `139` status `ready` deltaP `10.6303` edge `0.0573` maxDD `-3.6233`
- `news_risk_high->metal_1h` score `0.1248` n `58` status `ready` deltaP `6.3752` edge `-0.0029` maxDD `-0.221`
- `news_risk_high->commodity_4h` score `0.0398` n `50` status `ready` deltaP `7.7744` edge `0.013` maxDD `-0.9213`
- `market_context_high->metal_1h` score `-0.2925` n `139` status `ready` deltaP `5.3085` edge `0.0058` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.4203` n `139` status `ready` deltaP `2.6343` edge `0.0009` maxDD `-0.7879`
- `market_context_high->index_24h` score `-0.4337` n `139` status `ready` deltaP `10.1569` edge `0.0288` maxDD `-1.5022`
- `market_context_high->fx_1h` score `-0.5143` n `139` status `ready` deltaP `1.5573` edge `-0.0021` maxDD `-0.4246`
- `market_context_high->commodity_4h` score `-0.5764` n `139` status `ready` deltaP `8.8535` edge `-0.002` maxDD `-2.8067`
- `market_context_high->index_4h` score `-0.8816` n `139` status `ready` deltaP `-2.1035` edge `0.0087` maxDD `-0.9491`
- `news_risk_high->crypto_major_1h` score `-0.9441` n `58` status `ready` deltaP `0.3768` edge `-0.0269` maxDD `-5.0651`
- `market_context_high->metal_4h` score `-0.9559` n `139` status `ready` deltaP `0.3411` edge `0.0085` maxDD `-2.3332`
- `market_context_high->commodity_1h` score `-1.0379` n `139` status `ready` deltaP `-2.4642` edge `-0.0101` maxDD `-2.19`
- `news_risk_high->index_1h` score `-1.2279` n `58` status `ready` deltaP `-10.7991` edge `-0.0028` maxDD `-0.2026`
- `news_risk_high->crypto_major_4h` score `-1.3448` n `50` status `ready` deltaP `10.6463` edge `-0.0016` maxDD `-14.0091`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

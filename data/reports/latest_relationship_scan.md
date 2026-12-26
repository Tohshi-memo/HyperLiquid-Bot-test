# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T06:37:31.612111+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `11887`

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

- `news_risk_high->unknown_1h` score `5.2469` n `58` status `ready` deltaP `0.5463` edge `0.4612` maxDD `-1.2083`
- `news_risk_high->fx_4h` score `1.2436` n `58` status `ready` deltaP `23.6052` edge `0.0042` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `1.1557` n `58` status `ready` deltaP `17.914` edge `0.0027` maxDD `-0.0655`
- `news_risk_high->crypto_alt_1h` score `0.7797` n `58` status `ready` deltaP `8.6954` edge `0.059` maxDD `-1.4929`
- `market_context_high->metal_24h` score `0.1298` n `139` status `ready` deltaP `9.3313` edge `0.0564` maxDD `-3.6233`
- `news_risk_high->metal_1h` score `0.1289` n `58` status `ready` deltaP `6.4533` edge `-0.0029` maxDD `-0.221`
- `news_risk_high->metal_4h` score `-0.0245` n `58` status `ready` deltaP `6.5659` edge `-0.0037` maxDD `-0.4576`
- `market_context_high->metal_1h` score `-0.2885` n `139` status `ready` deltaP `5.3866` edge `0.0058` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.4011` n `139` status `ready` deltaP `3.0035` edge `0.0009` maxDD `-0.7879`
- `market_context_high->index_24h` score `-0.4275` n `139` status `ready` deltaP `10.2303` edge `0.0291` maxDD `-1.5022`
- `news_risk_high->crypto_alt_4h` score `-0.454` n `58` status `ready` deltaP `9.9145` edge `0.051` maxDD `-10.0241`
- `market_context_high->fx_1h` score `-0.5551` n `139` status `ready` deltaP `1.0323` edge `-0.002` maxDD `-0.4246`
- `market_context_high->commodity_4h` score `-0.573` n `139` status `ready` deltaP `8.9178` edge `-0.002` maxDD `-2.8067`
- `news_risk_high->commodity_4h` score `-0.689` n `58` status `ready` deltaP `2.6663` edge `0.0093` maxDD `-1.0925`
- `market_context_high->index_4h` score `-0.8198` n `139` status `ready` deltaP `-0.9615` edge `0.009` maxDD `-0.9491`
- `market_context_high->metal_4h` score `-0.9099` n `139` status `ready` deltaP `1.1826` edge `0.0088` maxDD `-2.3332`
- `news_risk_high->crypto_major_1h` score `-0.9579` n `58` status `ready` deltaP `0.0051` edge `-0.0262` maxDD `-5.0651`
- `market_context_high->commodity_1h` score `-1.0679` n `139` status `ready` deltaP `-2.995` edge `-0.0104` maxDD `-2.19`
- `news_risk_high->index_1h` score `-1.1984` n `58` status `ready` deltaP `-10.4299` edge `-0.0028` maxDD `-0.2026`
- `market_context_high->equity_24h` score `-1.3872` n `139` status `ready` deltaP `6.097` edge `0.3112` maxDD `-23.0422`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

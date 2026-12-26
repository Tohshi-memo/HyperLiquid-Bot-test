# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T07:37:32.356184+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `11861`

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

- `news_risk_high->unknown_1h` score `2.9792` n `59` status `ready` deltaP `0.5658` edge `0.2721` maxDD `-1.2083`
- `news_risk_high->fx_4h` score `1.2424` n `58` status `ready` deltaP `23.6052` edge `0.0041` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `1.0574` n `59` status `ready` deltaP `16.7005` edge `0.0026` maxDD `-0.0655`
- `news_risk_high->crypto_alt_1h` score `0.5814` n `59` status `ready` deltaP `7.9265` edge `0.0525` maxDD `-1.8851`
- `news_risk_high->metal_1h` score `0.1535` n `59` status `ready` deltaP `6.9268` edge `-0.0029` maxDD `-0.221`
- `market_context_high->metal_24h` score `0.0684` n `139` status `ready` deltaP `8.6381` edge `0.0559` maxDD `-3.6233`
- `news_risk_high->metal_4h` score `0.0008` n `58` status `ready` deltaP `7.0225` edge `-0.0035` maxDD `-0.4576`
- `market_context_high->metal_1h` score `-0.3003` n `139` status `ready` deltaP `5.1588` edge `0.0058` maxDD `-0.9622`
- `news_risk_high->crypto_alt_4h` score `-0.3779` n `58` status `ready` deltaP `10.5233` edge `0.0567` maxDD `-10.0241`
- `market_context_high->index_1h` score `-0.397` n `139` status `ready` deltaP `3.0834` edge `0.0009` maxDD `-0.7879`
- `market_context_high->index_24h` score `-0.4275` n `139` status `ready` deltaP `10.2303` edge `0.0291` maxDD `-1.5022`
- `market_context_high->fx_1h` score `-0.561` n `139` status `ready` deltaP `0.9585` edge `-0.002` maxDD `-0.4246`
- `market_context_high->commodity_4h` score `-0.5983` n `139` status `ready` deltaP `8.4611` edge `-0.0022` maxDD `-2.8067`
- `news_risk_high->commodity_4h` score `-0.7279` n `58` status `ready` deltaP `2.2096` edge `0.0091` maxDD `-1.0925`
- `market_context_high->index_4h` score `-0.7874` n `139` status `ready` deltaP `-0.3526` edge `0.0091` maxDD `-0.9491`
- `market_context_high->metal_4h` score `-0.8845` n `139` status `ready` deltaP `1.6392` edge `0.009` maxDD `-2.3332`
- `news_risk_high->crypto_major_1h` score `-0.9915` n `59` status `ready` deltaP `-0.6495` edge `-0.0256` maxDD `-5.1079`
- `market_context_high->commodity_1h` score `-1.0878` n `139` status `ready` deltaP `-3.3624` edge `-0.0105` maxDD `-2.19`
- `news_risk_high->index_1h` score `-1.2399` n `59` status `ready` deltaP `-10.9637` edge `-0.0027` maxDD `-0.2026`
- `market_context_high->equity_24h` score `-1.388` n `139` status `ready` deltaP `6.097` edge `0.3111` maxDD `-23.0422`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.

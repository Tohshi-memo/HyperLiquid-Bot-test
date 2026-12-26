# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T07:22:27.677582+00:00`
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

- `news_risk_high->unknown_1h` score `5.0066` n `58` status `ready` deltaP `0.2736` edge `0.443` maxDD `-1.2083`
- `news_risk_high->fx_4h` score `1.2424` n `58` status `ready` deltaP `23.6052` edge `0.0041` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `1.1498` n `58` status `ready` deltaP `17.8402` edge `0.0027` maxDD `-0.0655`
- `news_risk_high->crypto_alt_1h` score `0.7893` n `58` status `ready` deltaP `8.7704` edge `0.0593` maxDD `-1.4929`
- `news_risk_high->metal_1h` score `0.1248` n `58` status `ready` deltaP `6.3752` edge `-0.0029` maxDD `-0.221`
- `market_context_high->metal_24h` score `0.0834` n `139` status `ready` deltaP `8.8114` edge `0.056` maxDD `-3.6233`
- `news_risk_high->metal_4h` score `-0.0079` n `58` status `ready` deltaP `6.8703` edge `-0.0036` maxDD `-0.4576`
- `market_context_high->metal_1h` score `-0.2925` n `139` status `ready` deltaP `5.3085` edge `0.0058` maxDD `-0.9622`
- `news_risk_high->crypto_alt_4h` score `-0.3975` n `58` status `ready` deltaP `10.3711` edge `0.0552` maxDD `-10.0241`
- `market_context_high->index_1h` score `-0.4047` n `139` status `ready` deltaP `2.9337` edge `0.0009` maxDD `-0.7879`
- `market_context_high->index_24h` score `-0.4275` n `139` status `ready` deltaP `10.2303` edge `0.0291` maxDD `-1.5022`
- `market_context_high->fx_1h` score `-0.561` n `139` status `ready` deltaP `0.9585` edge `-0.002` maxDD `-0.4246`
- `market_context_high->commodity_4h` score `-0.5983` n `139` status `ready` deltaP `8.4611` edge `-0.0022` maxDD `-2.8067`
- `news_risk_high->commodity_4h` score `-0.7279` n `58` status `ready` deltaP `2.2096` edge `0.0091` maxDD `-1.0925`
- `market_context_high->index_4h` score `-0.7961` n `139` status `ready` deltaP `-0.5048` edge `0.009` maxDD `-0.9491`
- `market_context_high->metal_4h` score `-0.8932` n `139` status `ready` deltaP `1.487` edge `0.0089` maxDD `-2.3332`
- `news_risk_high->crypto_major_1h` score `-0.9518` n `58` status `ready` deltaP `0.0774` edge `-0.0259` maxDD `-5.0651`
- `market_context_high->commodity_1h` score `-1.08` n `139` status `ready` deltaP `-3.2127` edge `-0.0105` maxDD `-2.19`
- `news_risk_high->index_1h` score `-1.204` n `58` status `ready` deltaP `-10.4997` edge `-0.0028` maxDD `-0.2026`
- `market_context_high->equity_24h` score `-1.3864` n `139` status `ready` deltaP `6.097` edge `0.3113` maxDD `-23.0422`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
